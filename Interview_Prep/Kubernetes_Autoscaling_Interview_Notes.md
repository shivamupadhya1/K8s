# Kubernetes autoscaling | Interview revision

**On-premises Kubernetes and Amazon EKS** · HPA, VPA, Cluster Autoscaler, Karpenter and KEDA

> **30-second interview answer**  
> I first check whether the application needs more replicas, more resources per replica or more worker capacity. HPA changes the replica count. VPA recommends or adjusts resource requests. If new Pods cannot fit, Cluster Autoscaler can expand an eligible node group, or Karpenter can provision suitable nodes. I verify that the new Pods become Ready and that latency and error rates recover.

[Quick comparison](#quick-comparison) · [HPA](#horizontal-pod-autoscaler) · [VPA](#vertical-pod-autoscaler) · [Worker capacity](#worker-capacity) · [Troubleshooting](#troubleshooting) · [Interview practice](#interview-practice)

## Quick comparison

| Requirement | Choose | What changes | Main signal |
|---|---|---|---|
| Handle more concurrent requests | HPA | Number of replicas | CPU, memory, custom or external metrics |
| Right-size a JBoss container | VPA | CPU and memory requests, optionally limits | Observed usage and historical peaks |
| Grow an EKS managed node group | Cluster Autoscaler | Desired size of an existing Auto Scaling Group (ASG) | Pods that would fit on additional nodes |
| Choose capacity for different workload types | Karpenter | Nodes provisioned within NodePool constraints | Pending Pod requests, labels, topology and capacity availability |
| Start consumers when messages arrive | KEDA | Replicas of an event-driven workload | Queue depth, Kafka lag or another supported trigger |

**Two metrics tools to distinguish**

- **Metrics Server** collects recent CPU and memory data from kubelets and exposes the resource metrics API. This is the common source for HPA resource metrics and `kubectl top`.
- **Prometheus** stores time-series data for monitoring and historical analysis. To scale on a Prometheus query, use a suitable adapter or KEDA scaler. A Grafana dashboard alone does not expose a metric to HPA.

## Horizontal Pod Autoscaler

HPA periodically reads metrics and updates the target workload’s desired replica count through its scale interface. The Deployment controller and ReplicaSet create Pods. The scheduler selects nodes. Kubelet starts containers.

### Worked example

A Deployment has four Ready Pods with one application container each. Each requests **500m** CPU and has a **1000m** limit. Each currently consumes **400m**. The HPA target is **70%**.

| Step | Calculation | Result |
|---|---|---|
| Current utilization | 400m ÷ 500m × 100 | 80% |
| Raw recommendation | 4 × 80 ÷ 70 | 4.57 |
| Round up | ceil(4.57) | **5 replicas** |

**Formula** — `ceil(current replicas × current metric ÷ target metric)`

For CPU percentage, the denominator is the CPU **request**. Dividing by the limit would give 40% and lead to the wrong decision. With unequal requests, use total measured CPU divided by total CPU requests across the eligible Pods.

**Second example** — Four replicas at 90% utilization with a 60% target give `ceil(4 × 90 ÷ 60) = 6`. This is the raw recommendation. Missing metrics, startup readiness, tolerance, scaling policies and replica bounds can change the actual decision.

### Example configuration

The following resource block belongs under the application container in the existing `fintech` Deployment. The HPA below is a separate resource in the same namespace.

```yaml
# Deployment fragment under spec.template.spec.containers[]
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: "1"
    memory: 2Gi
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fintech-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fintech
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

**Read it aloud.** “Keep between two and ten replicas. Target average CPU usage of 70% of requests. Consider recent recommendations before reducing capacity.”

### Timing and common traps

| Typical upstream setting | Value | Meaning |
|---|---:|---|
| HPA sync interval | 15 seconds | How often the controller evaluates scaling |
| Tolerance | 10% | Small deviations around the target normally cause no action |
| Scale-up stabilization | 0 seconds | No default stabilization delay, though rate policies still apply |
| Scale-down stabilization | 300 seconds | Use the highest recommendation in the recent window to avoid rapid downscaling |

These are configurable defaults. A 10% tolerance around a 70% target is roughly 63–77%, because tolerance applies to the ratio. A five-minute scale-down window does not guarantee a scale-down exactly five minutes after traffic drops.

- With several metrics, HPA generally selects the highest replica recommendation. A failed metric can prevent scale-down while another valid metric may still trigger scale-up.
- For Pod-level CPU utilization, check CPU requests on all relevant containers, including sidecars. A missing request can make utilization undefined. A ContainerResource metric can target the application container specifically.
- When HPA owns scaling, make sure Jenkins, Helm or GitOps does not repeatedly reapply a fixed replica count.
- For a slow-starting JBoss application, configure startup and readiness probes. Base minimum replicas on how much traffic existing Pods can handle while new ones initialize.

## Vertical Pod Autoscaler

VPA estimates CPU and memory needs per container. It is installed separately in many clusters. The **recommender** calculates values, the **updater** initiates eligible changes, and the **admission webhook** applies recommendations when Pods are created.

| Mode | What to remember |
|---|---|
| `Off` | Produce recommendations for review without changing Pods |
| `Initial` | Apply recommendations only when Pods are created |
| `Recreate` | May evict Pods so replacements receive new settings |
| `InPlaceOrRecreate` | Try an in-place resize and fall back to recreation where supported |

Check the VPA and Kubernetes versions before choosing an update mode. For a first production review, start with recommendations.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: fintech-vpa
  namespace: production
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fintech
  updatePolicy:
    updateMode: "Off"
```

```bash
kubectl describe vpa fintech-vpa -n production
```

**JBoss example.** If memory usage grows continuously until every restart, investigate heap, native memory, direct buffers and thread pools. A larger memory recommendation can buy time without fixing a leak. Leave headroom above the JVM heap for non-heap usage.

**HPA and VPA together.** At 400m CPU usage, changing a request from 500m to 1000m changes reported utilization from 80% to 40% even though traffic is unchanged. Avoid two controllers independently acting on the same utilization signal. A practical combination is HPA on requests per second and VPA on resource requests, or VPA in recommendation-only mode.

## Worker capacity

### What happens during a traffic spike?

```mermaid
flowchart TD
    A[Traffic rises] --> B[HPA requests more replicas]
    B --> C[ReplicaSet creates Pods]
    C --> D{Can eligible nodes fit them?}
    D -->|Yes| E[Scheduler binds Pods]
    D -->|No| F[Pods remain unschedulable]
    F --> G{Can provisioned capacity help?}
    G -->|Yes| H[Add eligible workers]
    H --> E
    G -->|No| I[Fix constraints or capacity limits]
    E --> J[Startup and readiness checks]
    J --> K[Verify traffic and latency]
```

### Cluster Autoscaler vs Karpenter on EKS

| Decision | Cluster Autoscaler | Karpenter |
|---|---|---|
| Where does a new worker come from? | Expands a configured ASG-backed node group | Requests EC2 capacity using allowed provisioning choices |
| What constrains the choice? | Node group template, labels, taints and size bounds | NodePool requirements, EC2NodeClass, workload constraints and limits |
| How is excess capacity removed? | Removes eligible underused nodes when workloads can move safely | Applies disruption and consolidation policies |
| What should I inspect first? | Unschedulable Pod events, group maximum, discovery and autoscaler logs | Pod events, NodePools, NodeClaims, EC2NodeClass readiness and controller logs |

**Karpenter vocabulary**

- **NodePool** defines eligible instance characteristics, zones, purchase options, limits and disruption rules.
- **EC2NodeClass** defines AWS-specific launch settings such as AMIs, subnets, security groups and node identity.
- **NodeClaim** represents one request for node capacity. Inspect it when the instance does not launch or register.

Both approaches can use Spot or On-Demand capacity where configured. Neither guarantees a new node will be available. Check EC2 capacity, quotas, IAM and free subnet IPs. Avoid letting two node autoscalers compete to provision capacity for the same workloads.

### On-premises comparison

In a fixed nine-worker cluster, HPA can request additional replicas while worker count stays at nine. If no node fits, an operator or an integrated infrastructure provider must supply capacity. Adding ten generic workers will not fix a Pod that requires a missing GPU label or a specific storage topology.

### KEDA for queues

For a background worker consuming SQS messages or Kafka events, CPU may be low even while backlog grows. A KEDA ScaledObject can use backlog as the signal. With a suitable trigger and zero minimum, KEDA handles activation from zero and return to zero. HPA typically manages scaling between one and the configured maximum. Account for startup delay and downstream database capacity before choosing concurrency.

## Troubleshooting

**Start with one question. Did the desired replica count change?** If it stayed at three, investigate the metric and HPA. If it rose to ten, inspect what happened to the additional Pods.

```bash
kubectl config current-context
kubectl get hpa -n production
kubectl describe hpa fintech-hpa -n production
kubectl get deployment fintech -n production
kubectl get pods -n production -o wide
kubectl top pods -n production --containers
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

| Symptom | What to inspect | Likely action |
|---|---|---|
| HPA target shows unknown | HPA events, metrics API, individual CPU requests | Restore metrics collection or supply missing requests |
| HPA at 10, demand rising | ScalingLimited, maxReplicas, dependency saturation | Verify headroom before raising the cap |
| Desired 10, only 6 Pods created | Deployment and ReplicaSet events | Check quota, admission denial or controller failure |
| 10 created, 4 Pending with no node | FailedScheduling events and node allocated requests | Address shortages or placement constraints |
| Node assigned, Pod still starting | Mount, image, sandbox and probe events | Resolve the specific startup failure |
| All Pods Ready, latency remains high | Database pool, downstream API latency, throttling and request distribution | Investigate the bottleneck before adding more replicas |
| HPA scaled down but worker count stayed high | Group minimum, PDBs, topology, local storage and disruption limits | Check whether Pods can move safely |

### Worked incident • Low CPU but no room

Worker-01 has 8 allocatable cores. Existing Pods request 7 cores but use only 2. A new Pod requests 2 cores. Grafana shows 25% usage, yet the scheduler sees only **1 unrequested core**. The new Pod cannot fit there.

```bash
# Replace the example Pod and node names with the affected resources.
kubectl describe pod fintech-example -n production
kubectl describe node worker-01
kubectl get nodes -L topology.kubernetes.io/zone
kubectl get pdb -A
# On Karpenter-enabled clusters
kubectl get nodepools,nodeclaims,ec2nodeclasses
```

Compare **Allocated resources** in the node description with **Allocatable**. Review requests against historical peaks, including DaemonSet overhead. Add suitable capacity if needed. Verify Ready endpoints, latency and error rate after remediation.

## Interview practice

**1. Does a worker reaching 90% CPU automatically trigger Cluster Autoscaler?**

No. Its usual scale-up signal is an unschedulable Pod that could fit on a new node in an eligible group. CPU pressure may indirectly trigger HPA, which creates the demand for new nodes.

**2. How many replicas for five Pods at 95% utilization with a target of 70%?**

The raw recommendation is `ceil(5 × 95 / 70) = 7`. Check min/max bounds and scaling policies.

**3. Will HPA help if every Java replica is OOMKilled at startup?**

Extra replicas may repeat the same failure. First compare the memory limit with JVM heap plus native usage, inspect previous termination details and profile startup memory.

**4. Can I scale a StatefulSet or DaemonSet with HPA?**

A StatefulSet exposes the scale interface. Check replication and membership safety before automating it. A DaemonSet follows eligible node count and does not support HPA replica scaling.

**5. How do I scale on an application metric?**

Expose a meaningful metric such as requests per second through a compatible metrics API or KEDA scaler. Verify the metric, target, replica cap and application response under load.

**6. Do I always need Metrics Server?**

Standard CPU and memory scaling needs a resource metrics provider, commonly Metrics Server. Custom or external metrics rely on their respective providers.

**7. Why are four Pods still Pending after adding a worker?**

Check the exact scheduling event. The new node may have the wrong taint, zone or label, insufficient allocatable memory or a full Pod capacity. One EBS-backed Pod may require a specific AZ.

**8. Can scaling down cause an outage?**

Yes. Test graceful shutdown, readiness and minimum replica settings. PDBs help with voluntary node evictions. They do not prevent a Deployment from reducing its own replica count when HPA scales it down.

**9. When would you choose Karpenter?**

I would consider it when EKS workloads have varied instance needs and flexible capacity choices. For a small set of well-defined managed node groups, Cluster Autoscaler may be simpler to operate.

**10. What would you monitor during a scale-out?**

Compare desired, current and Ready replicas. Watch Pending Pods, time to Ready, node provisioning failures, p95 latency, 5xx rates and downstream saturation. Recovery means user requests succeed within the expected latency.

### Final recall

- [ ] Explain why 400m usage against a 500m request is 80%.
- [ ] Calculate the HPA recommendation and round up.
- [ ] Distinguish a missing metric from an unschedulable Pod.
- [ ] Explain why idle CPU can coexist with FailedScheduling.
- [ ] Name one reason a new EKS worker cannot help.
- [ ] Explain why a slow JBoss startup affects minimum replica planning.

## Official references

- [Kubernetes HPA algorithm and scaling behavior](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Kubernetes VPA components and update modes](https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/)
- [Kubernetes resource requests and limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Amazon EKS Cluster Autoscaler best practices](https://docs.aws.amazon.com/eks/latest/best-practices/cluster-autoscaling.html)
- [Karpenter NodePools](https://karpenter.sh/docs/concepts/nodepools/) · [NodeClasses](https://karpenter.sh/docs/concepts/nodeclasses/) · [NodeClaims](https://karpenter.sh/docs/concepts/nodeclaims/)
- [KEDA workload scaling](https://keda.sh/docs/latest/concepts/scaling-deployments/)
