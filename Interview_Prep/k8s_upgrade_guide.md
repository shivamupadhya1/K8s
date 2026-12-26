# Kubernetes interviews • On-premises and Amazon EKS

**Shivam Upadhyay | DevOps practice • 3 years’ experience**

Use the questions at the end for a mock interview. Answer aloud before reading each model answer. For every incident, explain what broke, what evidence you would collect, how you would recover and how you would prove recovery.

**Practice environments.** On premises, assume kubeadm on CentOS Stream 9, three control planes with stacked etcd, nine workers, containerd, Calico, kube-proxy, HAProxy and a Keepalived virtual IP. On AWS, assume standard EKS with an EC2 managed node group across three Availability Zones, six workers, VPC CNI and EBS CSI. The example upgrade is 1.34 → 1.35. Check supported versions and exact patch releases before a real change. Use “I would” for designs you have only practised.

## Contents

1. [Five-minute revision](#five-minute-revision)
2. [On-premises upgrade](#on-premises-upgrade)
3. [Quorum and recovery](#quorum-and-recovery)
4. [Draining and disruption budgets](#draining-and-disruption-budgets)
5. [Scheduling and storage](#scheduling-and-storage)
6. [EKS upgrades](#eks-upgrades)
7. [Worker registration failures](#worker-registration-failures)
8. [Private networking](#private-networking)
9. [Jenkins and access control](#jenkins-and-access-control)
10. [Mock interview](#mock-interview)
11. [Official references](#official-references)

## Five-minute revision

| When the interviewer asks about… | Lead with this distinction |
|---|---|
| Control plane first | A kubelet must be compatible with every API server it can reach, including the oldest one behind HAProxy. |
| One etcd member left out of three | No quorum, no new writes. Existing containers can continue. |
| Container OOM vs failed worker | Kubelet can restart a local container. A replacement Pod on another node needs controllers and scheduling. |
| PDB arithmetic | Count Ready Pods. A Running Pod can be unready. |
| Successful drain | Eviction succeeded. Check replacement readiness separately. |
| Hard vs soft anti-affinity | Hard filters out nodes. Soft influences their scores. |
| RWO | One writable node. Multiple local Pods may share it. RWOP limits access to one Pod. |
| EKS upgrade | Initiate control plane, managed node groups and compatible add-ons separately. |
| EC2 passes 2/2 but node is absent | Investigate initialization, API reachability and identity. |
| Private EKS | A public CIDR allowlist cannot create a route. EKS PrivateLink and the cluster API have different jobs. |
| Jenkins can list but cannot deploy | Verify the exact identity, namespace, API group, resource and verb. |

## On-premises upgrade

### What each component does

Keepalived moves the virtual IP between healthy load balancers. HAProxy directs clients to healthy API servers. Each kubeadm control plane normally runs local static Pods for the API server, controller manager, scheduler and etcd. Kubelet watches manifests under `/etc/kubernetes/manifests/` and calls containerd to run them. Kubelet itself typically runs as a systemd service.

A Deployment manages ReplicaSets. A ReplicaSet creates the required Pods. The scheduler selects eligible nodes. Kubelet runs containers there. Calico provides Pod networking and network policy. In this example kube-proxy programs iptables rules for Services.

### Before the change

1. Rehearse in a lower environment. Read release notes, check removed APIs, admission webhooks, CRDs, Helm charts, Calico, containerd, CSI, ingress and monitoring compatibility. Advance one minor version per kubeadm upgrade.
2. Check all API servers, HAProxy backends, etcd membership, available disk, certificates, workers, DNS and application health. Establish normal latency, request errors and throughput in Grafana.
3. Review PDBs, readiness probes, termination grace periods, single replicas, local storage and capacity after losing a node. Check placement rules and resource **requests** as well as current usage.
4. Verify off-cluster backups and a tested recovery plan. Agree to pause if quorum is at risk, replacements stay Pending or application errors exceed the agreed threshold.

```bash
kubectl config current-context
kubectl version
kubeadm version
kubelet --version
containerd --version
kubectl get nodes -o wide
kubectl get --raw='/readyz?verbose'
kubectl get pods -A -o wide
kubectl get deploy,sts,ds,pdb -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl top nodes
sudo kubeadm certs check-expiration
```

`kubectl top` requires a working metrics API. A single readiness check through the VIP only tests the backend that answered. Check each backend too.

### Back up stacked etcd

Example for a kubeadm control plane with matching etcd tools installed. Run in Bash with the authorized local health-check identity and verify paths first. Take the snapshot from one healthy endpoint.

```bash
sudo install -d -m 700 /backup
pki=/etc/kubernetes/pki/etcd
opts=(--endpoints=https://127.0.0.1:2379
      --cacert="$pki/ca.crt"
      --cert="$pki/healthcheck-client.crt"
      --key="$pki/healthcheck-client.key")
sudo etcdctl "${opts[@]}" endpoint health --cluster
sudo etcdctl "${opts[@]}" endpoint status --cluster -w table
snap="/backup/etcd-$(date +%Y%m%d-%H%M%S).db"
sudo etcdctl "${opts[@]}" snapshot save "$snap"
sudo etcdutl snapshot status "$snap" -w table
```

Protect the snapshot as sensitive data. Securely back up each control plane’s `/etc/kubernetes`, encryption configuration and necessary keys. Keep encrypted copies off-cluster. Snapshot status is a basic check. Test restoration in isolation. Back up databases and persistent volume contents separately.

### Upgrade sequence

**First control plane.** Configure the RPM repository for the target minor version. Select approved package versions from the listing. The uppercase values below are placeholders, and the blocks run on different hosts.

```bash
sudo dnf list --showduplicates kubeadm --disableexcludes=kubernetes
sudo dnf install -y kubeadm-APPROVED_RPM_VERSION --disableexcludes=kubernetes
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.35.PATCH
```

Kubeadm updates control plane manifests and, where applicable, local etcd. Kubelet reconciles those static Pods. Verify etcd, API readiness, load balancer health and application metrics before touching the next member.

**Second and third control planes.** Upgrade the kubeadm package locally on each, then run `sudo kubeadm upgrade node` on one at a time. Repeat health checks between nodes. Follow the Calico provider’s compatibility instructions for upgrade timing. Check CoreDNS and kube-proxy after kubeadm completes its add-on phases.

**Kubelets.** In this HA example, finish upgrading API servers behind the shared endpoint before moving any kubelet to 1.35. Drain each node before its kubelet minor update. On workers also upgrade the local kubeadm package and run `kubeadm upgrade node` to refresh node configuration. Do not repeat `upgrade apply` on every machine.

```bash
# Administration terminal
kubectl drain worker-01 --ignore-daemonsets --timeout=10m

# On worker-01, with the target RPM repository configured
sudo dnf install -y kubeadm-APPROVED_RPM_VERSION --disableexcludes=kubernetes
sudo kubeadm upgrade node
sudo dnf install -y kubelet-APPROVED_RPM_VERSION --disableexcludes=kubernetes
# Update kubectl to the approved version where installed.
sudo systemctl daemon-reload
sudo systemctl restart kubelet
sudo systemctl status kubelet

# Administration terminal, after confirming the new kubelet is healthy
kubectl get node worker-01 -o wide
kubectl wait --for=condition=Ready node/worker-01 --timeout=5m
kubectl uncordon worker-01
kubectl get pods -A -o wide
kubectl get pdb -A
```

**Stop at any error.** A timed-out drain may leave the node cordoned and some Pods evicted. Investigate before continuing. Repeat one worker at a time. Confirm replacement Pods are Ready and the disruption budget has recovered before the next drain.

**Post-upgrade.** Verify API and kubelet versions separately. Test DNS, service routing, ingress, storage mounts and a real application transaction. Compare Prometheus/Grafana latency and errors against baseline. Use Loki for application errors. Existing projects normally need no redeployment. If a control plane upgrade fails, pause, inspect static Pod logs with `crictl`, preserve healthy members and follow the tested recovery plan. A Helm rollback only affects an application release.

## Quorum and recovery

Quorum is `floor(N / 2) + 1`. Three members need two votes and tolerate one failure. Five need three and tolerate two. Count etcd members, regardless of the number of API servers.

**Incident.** During maintenance on CP1, CP2 fails. Both of their stacked etcd members are unavailable. CP3 cannot commit state changes by itself.

| Event | Expected behaviour |
|---|---|
| Existing healthy application Pods | May continue serving through existing network rules. Endpoint information can become stale. |
| New Deployment, HPA scale or scheduler binding | Requires persistent API changes and cannot complete normally. |
| Application container OOMKilled on a healthy worker | Kubelet can restart it in the same Pod according to its restart policy. The Pod UID stays the same, container ID changes and repeated failures lead to backoff. |
| Entire worker fails | No local recovery there. A replacement elsewhere requires the control plane to create and bind a Pod. |
| Normal worker failure with healthy etcd | Node health detection and eviction follow applicable timeouts and tolerations. ReplicaSet restores the count. Scheduler selects a worker. |

**Recovery order.** Stop the upgrade. Check power, disk, networking, peer connectivity, time, certificates and etcd logs. Recover an original member with its intact data to regain two votes. Verify leader, endpoint health and API writes. Restore full redundancy before continuing. If a majority is permanently lost, isolate failed members and follow the version-specific etcd disaster recovery procedure with a verified snapshot. Do not initialize an unrelated empty cluster or casually remove members during quorum loss.

## Draining and disruption budgets

| Operation | What happens |
|---|---|
| `kubectl cordon worker-01` | Blocks normal new scheduling and leaves workloads running. |
| `kubectl drain worker-01 --ignore-daemonsets` | Cordons and requests eviction of eligible Pods. DaemonSet Pods and static mirror Pods remain. |
| `kubectl uncordon worker-01` | Makes the node eligible again. Existing Pods stay where they are. |
| `--delete-emptydir-data` | Accepts loss of Pod-local emptyDir contents. Review data before use. |
| `kubectl drain --force` | Allows certain unmanaged Pods to be removed. PDB checks still apply. |
| `kubectl drain --disable-eviction` | Uses deletion and bypasses PDB checks. Direct Pod deletion also bypasses PDBs. |
| EKS node group update `--force` | Can proceed despite PDB protection. This can interrupt service. |

### Calculate allowed disruptions

A PodDisruptionBudget (PDB) limits voluntary evictions of matching Pods. Hardware failure, crashes and application rollouts can still reduce availability. A Deployment has its own rollout strategy.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payment-pdb
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: payment
```

For a single Deployment with integer counts and no in-flight evictions, choose one setting.

- `minAvailable: M` requires M healthy Pods.
- `maxUnavailable: U` requires desired replicas minus U healthy Pods.
- Allowed disruptions ≈ `max(0, currentHealthy - desiredHealthy)`. Use PDB status for the live decision.

| Desired | Ready | Budget | Required healthy | Allowed now |
|---:|---:|---|---:|---:|
| 3 | 3 | minAvailable 2 | 2 | 1 |
| 3 | 2 | minAvailable 2 | 2 | 0 |
| 5 | 4 | maxUnavailable 2 | 3 | 1 |
| 1 | 1 | minAvailable 1 | 1 | 0 |
| 4 | 4 | minAvailable 3 | 3 | 1 |
| 10 | 10 | maxUnavailable 2 | 8 | 2 |

**Your key practice case.** Five desired replicas, one crashing, two unavailable allowed. One is already unavailable. Only one additional healthy Pod can be evicted now. Two drains may start, but the second healthy eviction must wait for budget recovery.

```bash
kubectl get pdb -A
kubectl describe pdb payment-pdb -n production
kubectl get pods -n production -l app=payment -o wide
kubectl describe pod payment-c -n production
kubectl logs payment-c -n production --previous
```

If a healthy Pod is blocked, fix the unhealthy replica or safely add capacity. Check `unhealthyPodEvictionPolicy` when the eviction target itself is unhealthy. An unready Pod can behave differently from the healthy target in this example.

**Single replica with minAvailable 1.** Verify multi-replica safety, available capacity and storage first. Cordon the worker, scale to two, confirm the second Pod is Ready on another node and receiving requests, then verify one allowed disruption. Drain, upgrade, validate, uncordon. Coordinate with HPA or GitOps before manual scaling. Returning to one replica restores the original maintenance constraint.

## Scheduling and storage

### Why a successful drain can leave a Pending Pod

Three workers each host one payment replica. All three are Ready and `minAvailable: 2` permits one eviction. After draining worker-01, the ReplicaSet creates a new Pod. The scheduler must still find a legal placement.

```yaml
# Deployment fragment under spec.template.spec
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: payment
        topologyKey: kubernetes.io/hostname
```

| Rule | After draining worker-01 |
|---|---|
| Required (hard) | Worker-01 is cordoned. Workers 02 and 03 already host payment. Replacement stays Pending even with free CPU. |
| Preferred (soft) | The scheduler may place two replicas together if remaining constraints allow it. |
| After uncordoning | A Pending Pod can schedule. Already running Pods do not automatically rebalance. |

Use `kubectl describe pod POD -n production` and read FailedScheduling events. Add an eligible temporary fourth worker before maintenance for spare capacity, or finish the first upgrade and uncordon before more drains. Capacity tools include temporary on-premises VMs, EKS node group scaling, Cluster Autoscaler and Karpenter where configured.

A preferred rule uses `preferredDuringSchedulingIgnoredDuringExecution` with a weight and a `podAffinityTerm`. IgnoredDuringExecution means a later rule violation alone does not evict an existing Pod. For balanced placement, consider topology spread constraints with `kubernetes.io/hostname` or `topology.kubernetes.io/zone`. For rebalancing, use a controlled Eviction API request or a suitable Descheduler policy. A rollout restart changes every Pod over time and soft rules cannot guarantee worker-01.

### Persistent storage during maintenance

| Mode | Meaning |
|---|---|
| RWO • ReadWriteOnce | One node may mount read-write. Multiple Pods on that node may share it. |
| RWOP • ReadWriteOncePod | One Pod cluster-wide for supported CSI storage. |
| ROX • ReadOnlyMany | Multiple nodes read-only. |
| RWX • ReadWriteMany | Multiple nodes read-write when supported. |

**Scenario.** Two replicas need the same EBS-backed RWO claim. The second Pod on another worker can encounter Multi-Attach while the first worker holds the volume. The PDB remains blocked because the second replica never becomes Ready.

```bash
kubectl get pvc -n production
kubectl describe pvc payment-pvc -n production
kubectl get pv,storageclass,volumeattachments
kubectl describe pod payment-b -n production
```

- For shared files, consider EFS, NFS or CephFS if concurrent writers are safe. Plan a data migration. Editing the access mode cannot convert EBS into shared storage.
- For replicated databases, use per-replica PVCs and application-level replication or an operator. StatefulSet provides identity and storage association. The database handles replication.
- For a single writer without failover, agree on downtime, back up, stop writes gracefully, coordinate the PDB, verify clean detachment and restart on a compatible node. EBS requires the same AZ. Local volumes may need data movement. Never promise zero downtime from replica count alone.

## EKS upgrades

### Who owns what?

AWS runs the API servers and etcd. You plan the version change, workload protection, backups of required application state, add-on compatibility and worker updates. A standard managed node group receives an explicit update request. AWS handles EC2 replacement. No SSH-based kubeadm upgrade or direct etcd snapshot is required.

### Before and during the update

Check EKS Upgrade Insights, removed APIs, controllers and webhooks. Verify managed node versions match the current control plane before its next minor upgrade. Review VPC CNI, CoreDNS, kube-proxy, EBS CSI and autoscaler compatibility. Some dependencies require a preparatory update. Check PDBs, replicas, spare EC2 capacity and quotas by AZ. EKS can need up to five free IP addresses in cluster subnets for control plane interfaces. Workers and Pods need separate IP headroom.

Example for a standard EKS-provided AMI. Run each change separately and check its outcome before continuing.

```bash
export AWS_DEFAULT_REGION=ap-south-1
CLUSTER=production-eks
GROUP=production-workers
aws sts get-caller-identity
aws eks describe-cluster --name "$CLUSTER" --query 'cluster.[status,version]'
aws eks list-insights --cluster-name "$CLUSTER"
aws eks list-nodegroups --cluster-name "$CLUSTER"
aws eks list-addons --cluster-name "$CLUSTER"
aws eks describe-addon-versions --addon-name vpc-cni --kubernetes-version 1.35
```

```bash
# Control plane. Save the returned update ID.
aws eks update-cluster-version --name "$CLUSTER" --kubernetes-version 1.35
aws eks describe-update --name "$CLUSTER" --update-id CONTROL_PLANE_UPDATE_ID
```

Wait for Successful, cluster ACTIVE and version 1.35. Check API and application health. Then update each managed group separately.

```bash
aws eks update-nodegroup-version --cluster-name "$CLUSTER" \
  --nodegroup-name "$GROUP" --kubernetes-version 1.35
aws eks describe-update --name "$CLUSTER" --nodegroup-name "$GROUP" \
  --update-id NODEGROUP_UPDATE_ID
aws eks describe-nodegroup --cluster-name "$CLUSTER" --nodegroup-name "$GROUP" \
  --query 'nodegroup.[status,version,health.issues,updateConfig]'
```

Alternative commands using eksctl, in place of the corresponding AWS CLI requests.

```bash
eksctl upgrade cluster --name "$CLUSTER" --region ap-south-1 --version 1.35 --approve
# Only once the control plane upgrade has succeeded
eksctl upgrade nodegroup --cluster "$CLUSTER" --name "$GROUP" \
  --region ap-south-1 --kubernetes-version 1.35
```

Review managed add-on settings before selecting a compatible version. Self-managed add-ons may use Helm or manifests. Check DNS resolution, Pod networking, EBS mounts, ingress health and application error rates after every phase.

```bash
aws eks describe-addon --cluster-name "$CLUSTER" --addon-name vpc-cni
aws eks update-addon --cluster-name "$CLUSTER" --addon-name vpc-cni \
  --addon-version APPROVED_COMPATIBLE_VERSION
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
```

### What happens inside a default managed node group update?

1. **Setup.** EKS prepares a launch template version with the selected AMI. For a customer-supplied AMI, prepare and specify the correct compatible launch template version.
2. **Scale up.** EKS temporarily raises ASG desired and maximum size. With three AZs and node group maxUnavailable 1, plan for up to six additional instances. The increase is based on the larger of up to twice the AZ count and maxUnavailable. Desired 6 may rise to 12 and maximum 10 to 16. Actual running counts vary.
3. **Replace.** EKS checks that new workers join and become Ready, drains old nodes in batches and terminates them. New instances have new IDs and usually different IPs. The DEFAULT strategy launches first. MINIMAL removes old capacity first and needs separate availability planning.
4. **Scale down.** Temporary capacity is removed, subject to autoscaling activity. Verify the actual node count, versions and workloads.

**Two controls with the same name.** Node group `maxUnavailable` controls worker update concurrency. PDB `maxUnavailable` limits unavailable matching Pods during voluntary evictions. Deployment rollout `maxUnavailable` is a third, separate setting.

### Incident A • PodEvictionFailure

EKS cannot evict a Pod on an old node within the 15-minute drain window. Payment has 3/3 Ready and minAvailable 3. Order has 3/3 and requires 2. User has 3/3 and requires 1. Payment is the likely blocker if a payment Pod is on the affected worker.

```bash
kubectl get pdb -A
kubectl get pods -A -o wide --field-selector spec.nodeName=WORKER_NAME
kubectl describe pdb payment-pdb -n production
kubectl scale deployment/payment --replicas=4 -n production
kubectl rollout status deployment/payment -n production --timeout=5m
kubectl get pods -n production -l app=payment -o wide
kubectl get pdb payment-pdb -n production
```

Scale only if safe. Four Ready and minAvailable 3 gives one allowed disruption. A fourth Pod showing 0/1 Running still gives zero. Retry the normal node group update after verifying the budget. Investigate overlapping PDBs or workloads tolerating all taints if it still fails. Reconcile desired capacity afterwards. Using EKS force can break availability and interrupt requests.

## Worker registration failures

### Incident B • NodeCreationFailure

EC2 status checks pass but the replacement is missing from `kubectl get nodes`. EKS expects managed nodes to join within 15 minutes. Begin with the update error and compare the working and failing launch templates, including AMI, user data, instance profile, security groups, subnet and AZ.

| Observation | First checks |
|---|---|
| EC2 launch fails | Quotas, instance type availability, launch template and subnet addresses |
| Running EC2, node absent | Bootstrap, kubelet logs, API route, DNS, TLS and node identity |
| Node exists but NotReady | Node conditions, containerd, CNI initialization and Pod IPs |
| Node Ready, Pod ImagePullBackOff | Image tag, registry permissions, DNS, ECR and S3 access |
| Pod Pending with FailedScheduling | Requests, affinity, taints, PVC topology and available nodes |

### Identity checklist

The cluster role serves EKS. The node IAM role is attached through an EC2 instance profile and trusts `ec2.amazonaws.com` for `sts:AssumeRole`. Pod Identity or IRSA grants selected workloads their own permissions. A Jenkins deployment role has another purpose and should be scoped separately.

- Confirm `AmazonEKSWorkerNodePolicy` and `AmazonEC2ContainerRegistryPullOnly` or equivalent least-privilege permissions.
- Provide IPv4 CNI permissions such as `AmazonEKS_CNI_Policy`, preferably through a dedicated workload identity. Verify the correct policy for the network family.
- Determine authentication mode. API uses access entries, CONFIG_MAP uses the legacy aws-auth ConfigMap, and API_AND_CONFIG_MAP supports both. Managed node groups normally arrange node access. Verify the actual role before editing any mappings.

```bash
aws eks describe-nodegroup --cluster-name "$CLUSTER" --nodegroup-name "$GROUP" \
  --query 'nodegroup.[nodeRole,launchTemplate,subnets,health.issues]'
aws iam list-attached-role-policies --role-name EKSWorkerNodeRole
aws iam get-role --role-name EKSWorkerNodeRole --query Role.AssumeRolePolicyDocument
aws eks describe-cluster --name "$CLUSTER" --query cluster.accessConfig
aws eks list-access-entries --cluster-name "$CLUSTER"
# Only where legacy mappings are in use
kubectl get configmap aws-auth -n kube-system -o yaml
```

### AMI and boot sequence

An EKS-optimized AMI provides worker components such as kubelet, containerd and initialization tooling. A generic EC2 image needs compatible tooling and configuration. The legacy AL2 path used `/etc/eks/bootstrap.sh`. For the 1.35 example use a supported image such as AL2023 with `nodeadm`.

A standard EKS-selected managed AMI receives bootstrap configuration from EKS. When specifying a custom AMI ID, verify the required user data yourself. Example NodeConfig content for AL2023 follows. This is a fragment for the appropriate user-data format. Replace every example value.

```yaml
apiVersion: node.eks.aws/v1alpha1
kind: NodeConfig
spec:
  cluster:
    name: production-eks
    apiServerEndpoint: https://EXAMPLE.eks.amazonaws.com
    certificateAuthority: BASE64_ENCODED_CLUSTER_CA
    cidr: 172.20.0.0/16
```

The CIDR is the actual Kubernetes Service CIDR. EKS-optimized AL2023 automatically runs nodeadm in phases. Avoid running initialization a second time in user data.

```bash
# On the affected worker through an authorized session
sudo cloud-init status --long
sudo tail -100 /var/log/cloud-init-output.log
sudo tail -100 /var/log/cloud-init.log
sudo journalctl -b -u nodeadm-config -u nodeadm-run --no-pager
sudo systemctl status containerd kubelet
sudo journalctl -b -u kubelet -u containerd -n 150 --no-pager
sudo crictl info
```

Inspect logs locally and redact tokens or credentials before sharing. After correcting the launch template or connectivity, retry the update and verify new nodes join, become Ready and run healthy Pods.

## Private networking

### Two endpoints, two jobs

| Operation | Destination |
|---|---|
| `aws eks describe-cluster` or `aws eks update-kubeconfig` | AWS EKS management API. The CLI retrieves cluster details and writes a local context. |
| `aws eks get-token` | Uses AWS credentials to generate a token. It does not prove connectivity to Kubernetes. |
| Kubelet registration, `kubectl get nodes` and Helm deployment | The cluster’s Kubernetes API server on TCP 443. Standard on-premises kubeadm commonly uses 6443. |

The EKS interface endpoint `com.amazonaws.ap-south-1.eks` gives private access to AWS management operations. To reach the Kubernetes API privately, enable **private endpoint access on the cluster** and verify routing, DNS and security groups.

### Private worker with a public-only cluster API

Allowing `0.0.0.0/0` accepts any IPv4 source at the endpoint. A private worker with no internet egress still has no path. Either enable private cluster access or use a public NAT gateway with an Elastic IP. For NAT, route the private subnet’s default traffic to NAT and the NAT public subnet’s default traffic to an internet gateway. Include the NAT public address in any restricted public allowlist.

With both cluster endpoints enabled, VPC clients can use the private path and approved external clients can use the public one. With private-only access, administrators need connectivity into the VPC or a host inside it.

### Network checks

| Direction | Check |
|---|---|
| Worker or deployment agent to cluster API | TCP 443, private endpoint cluster security group ingress, client egress |
| Control plane to kubelet | TCP 10250 for operations including logs and exec |
| Client to configured DNS resolver | DNS resolution, TCP/UDP 53 where applicable, VPC DNS support and hostnames |
| Worker to AWS interface endpoints | HTTPS 443, private DNS, endpoint security group ingress and endpoint policies |
| VPC or connected network | Forward and return routes, stateless NACL return ports and DNS forwarding where required |

```bash
aws eks describe-cluster --name "$CLUSTER" --query 'cluster.[endpoint,resourcesVpcConfig]'
# Run these tests FROM the machine that is failing. Use the hostname without https://
HOST=REPLACE_WITH_CLUSTER_HOSTNAME
getent hosts "$HOST"
nc -zv "$HOST" 443
# Use a trusted copy of the cluster CA for the TLS test
curl --connect-timeout 5 --cacert cluster-ca.pem "https://$HOST/readyz"
```

An HTTP 401 or 403 after verified TLS shows the request reached an HTTP server. A timeout points first to network reachability. `no such host` points to DNS. An x509 error warrants checking hostname, CA and time. Never solve a certificate problem by permanently disabling verification.

### No NAT design

Choose endpoints for the services actually used. Private Kubernetes API access alone does not guarantee image pulls, CNI operations or logging.

| Endpoint suffix in the region | Why it may be needed |
|---|---|
| `ecr.api` and `ecr.dkr` | ECR authentication and container registry traffic |
| `s3` gateway endpoint | Download ECR layers stored in S3. Associate the right route tables. |
| `ec2` | EC2 operations including VPC CNI interactions |
| `sts` | Regional STS calls, including IRSA where used |
| `eks-auth` | EKS Pod Identity |
| `eks` | Management API calls including DescribeCluster if used |
| `logs` | CloudWatch Logs |
| `ssm` and `ssmmessages` | Systems Manager connectivity. Check agent and regional requirements. |

### Office laptop scenario

An internet-connected laptop can reach the AWS management API and build a kubeconfig. It cannot reach a private 10.x cluster endpoint without a route. More IAM privileges cannot fix a TCP timeout. Use Site-to-Site VPN or Direct Connect for office connectivity, Client VPN for an individual, or a managed administration host inside the VPC. An approved bastion or CloudShell VPC environment is another option.

```bash
aws ssm start-session --target INSTANCE_ID --region ap-south-1
# Inside the private administration host with its authorized identity
aws eks update-kubeconfig --name production-eks --region ap-south-1
kubectl get nodes
```

The host needs SSM Agent, a suitable role and service connectivity. Session permission and Kubernetes permission are separate.

## Jenkins and access control

### Three ways to deliver from an office Jenkins controller

Keep the familiar SVN checkout, Maven tests, SonarQube and OWASP checks, Podman build and image push. Pass an immutable image reference and the matching chart or manifest to the deployment stage. If EKS cannot reach an office Nexus registry, publish approved images to a reachable registry such as ECR. Make sure the agent can retrieve its deployment artifacts too.

| Design | How it works | Dependency |
|---|---|---|
| Hybrid link | An office agent runs Helm or kubectl over VPN or Direct Connect. | DNS, routes, TCP 443 and cluster authorization |
| EC2 Jenkins agent | Run agent.jar under systemd in AWS. Assign the deployment stage to `eks-deploy`. | WebSocket over HTTPS can carry the agent connection only if the controller is reachable through an approved route or gateway. |
| SSM Run Command | Jenkins calls AWS APIs. A private managed host executes a reviewed deployment script and reports the result. | Both sides need relevant AWS service access. A direct office-to-VPC route is unnecessary. |

GitOps is another option. Jenkins updates an approved manifest repository. An in-cluster controller such as Argo CD reconciles it. This requires repository access and scoped controller permissions.

**Jenkins example.** This stage assumes a trusted upstream stage stashed a reviewed Deployment manifest under the name `release`. The example uses a temporary kubeconfig and fails if the rollout does not complete.

```groovy
stage('Deploy payment') {
    agent { label 'eks-deploy' }
    steps {
        unstash 'release'
        sh '''
          set -eu
          export KUBECONFIG="$(mktemp)"
          trap 'rm -f "$KUBECONFIG"' EXIT
          aws sts get-caller-identity
          aws eks update-kubeconfig --name production-eks --region ap-south-1
          kubectl auth can-i patch deployments.apps -n production
          kubectl apply -n production -f payment-deployment.yaml
          kubectl rollout status deployment/payment -n production --timeout=5m
        '''
    }
}
```

**SSM alternative.** Use a custom approved document restricted to a deployment host and validated release identifier. The following names are examples. Jenkins needs scoped SendCommand and result access. Treat a failed or timed-out wait as a failed build and retrieve the command status. The host needs Systems Manager connectivity, artifact access and a separate deployment identity.

```bash
id=$(aws ssm send-command --region ap-south-1 --instance-ids INSTANCE_ID \
  --document-name DeployApprovedPaymentRelease --parameters 'Release=["v192"]' \
  --query Command.CommandId --output text)
aws ssm wait command-executed --region ap-south-1 --command-id "$id" --instance-id INSTANCE_ID
aws ssm get-command-invocation --region ap-south-1 --command-id "$id" \
  --instance-id INSTANCE_ID --query '[Status,ResponseCode]'
```

For long rollouts, implement bounded polling appropriate to the deployment timeout. For Helm releases, inspect `helm history payment -n production` before selecting a known-good revision with `helm rollback payment REVISION -n production --wait`. A release rollback does not restore database contents.

### Solved final scenario • Jenkins gets Forbidden

**Evidence.** Kubeconfig creation succeeds. Listing Pods in production works. Applying a new Deployment fails with `cannot create resource "deployments" in API group "apps"`.

1. This is an authorization failure. The server received the request and identified a caller. Verify the identity is the intended Jenkins role.
2. Listing Pods uses `list` on the core group. Creating Deployments uses `create` on `apps/deployments`. Updating an existing object with apply often needs `get` and `patch`.
3. AWS AdministratorAccess does not by itself grant Kubernetes write access. Avoid granting broad AWS permissions to fix one Kubernetes verb.
4. An IAM role supplies an AWS identity and AWS permissions. A Kubernetes Role lists allowed resource operations in a namespace. A RoleBinding grants those rules to a user, group or ServiceAccount.
5. For production-only deployment, map the dedicated Jenkins IAM role to a Kubernetes group and bind it in `production`. Check all other access grants because permissions are additive.
6. Choose a RoleBinding. It can reference a local Role or a reusable ClusterRole within that namespace. A ClusterRoleBinding grants its rules across the cluster.

**First run on the same executor and with the same credentials as the failed job.**

```bash
aws sts get-caller-identity
kubectl config current-context
kubectl auth whoami
kubectl auth can-i list pods -n production
kubectl auth can-i create deployments.apps -n production
kubectl auth can-i patch deployments.apps -n production
```

**Example administrative setup.** For API or API_AND_CONFIG_MAP authentication, an authorized administrator can create a STANDARD access entry if one does not exist. For an existing entry inspect and preserve its current groups. Use the IAM role ARN, not a temporary STS session ARN. Ensure the role can call eks:DescribeCluster for update-kubeconfig.

```bash
aws eks create-access-entry --region ap-south-1 --cluster-name production-eks \
  --principal-arn arn:aws:iam::111122223333:role/JenkinsDeployRole \
  --type STANDARD --kubernetes-groups jenkins-deployers
```

Example for applying Deployment manifests and checking status in an existing production namespace. An administrator applies these objects. The pipeline should not grant itself roles.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployment-writer
  namespace: production
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "patch", "update"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: jenkins-production
  namespace: production
subjects:
  - kind: Group
    name: jenkins-deployers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: deployment-writer
  apiGroup: rbac.authorization.k8s.io
```

**Verify scope.** Repeat the positive tests and check `kubectl auth can-i create deployments.apps -n staging`. Expect no for staging if no other grant applies. This example covers Deployments in the namespace. Helm normally needs release storage permissions and rights for resources rendered by the chart. Review chart contents separately. Creating workloads can indirectly expose sensitive service accounts or mounted Secrets, so enforce workload restrictions and protect production pipeline inputs.

## Mock interview

Cover the answers, give yourself 45 seconds per question and record your weak points. Score 0 for a guess, 1 for the right concept, 2 for an explanation with evidence and a recovery check.

### Round 1 • On-premises

**1. Walk me through upgrading three control planes and nine workers.**

I rehearse the change, verify compatibility and capacity, protect etcd and application data, then upgrade one control plane at a time. I validate quorum and API health after each. Once all API servers support the new kubelet, I drain and update each node, check workload recovery and uncordon. I compare live traffic and error rates with baseline.

**2. Why can’t you upgrade every control plane at once?**

Two of three stacked etcd members must communicate to commit writes. Taking down two can prevent recovery actions even while existing applications serve traffic.

**3. What is different on the first control plane?**

After updating kubeadm, I use upgrade plan and upgrade apply on the first member. Subsequent control planes and workers use upgrade node for their local changes.

**4. A container dies during quorum loss. Will it restart?**

On a healthy worker, kubelet can restart it within the existing Pod under its restart policy. If the worker dies, creating a replacement on another worker needs a working control plane.

**5. Are all Pods restarted by kubelet static Pods?**

No. Kubelet manages containers for both kinds. A static Pod gets its definition from local configuration. A Deployment Pod is created through the API and normally scheduled.

**6. How do you recover when just one of three etcd members survives?**

Pause changes and try to bring an original second member back with its data. If the majority is permanently lost, use the tested disaster recovery process. Verify the leader, API writes and redundancy.

**7. Five desired replicas, four Ready, maxUnavailable two. How many can I evict?**

One additional healthy Pod. Three must remain healthy. Check the live PDB before draining.

**8. Three desired, two Ready, minAvailable two. Can I drain a healthy replica?**

No. Investigate the failing Pod’s events and previous logs or safely add a Ready replica. A fourth Pod that is unready does not help.

**9. How would you upgrade a single-replica service with minAvailable one?**

Check that parallel instances are safe. Cordon, scale, verify another Ready endpoint elsewhere, confirm the budget and drain. If it needs exclusive storage, design failover or agree on downtime.

**10. Why did drain finish while the replacement stayed Pending?**

Eviction was allowed, but no eligible worker remained. Check events for scheduling constraints. Hard anti-affinity can block placement even with ample resources.

**11. Will uncordoning automatically move a running replica?**

No. It opens the worker for future scheduling. Consider a controlled eviction or Descheduler policy. Direct deletion bypasses the PDB.

**12. How do RWO and RWOP differ?**

RWO permits read-write mounting on one node. RWOP restricts use to one Pod. A second worker cannot concurrently mount the same typical EBS RWO claim for writing.

### Round 2 • EKS operations

**13. What changes when the cluster is EKS?**

AWS runs the control plane and etcd. I review insights, available subnet IPs, quotas, add-ons and readiness. I initiate the control plane update, then update standard managed workers and compatible add-ons separately.

**14. Do you SSH to each EKS worker to upgrade kubelet?**

No. I request a managed group update through EKS, AWS CLI or eksctl. Under DEFAULT, EKS launches replacement EC2 instances with a new AMI, checks readiness, drains old workers and terminates them.

**15. Can a group with desired six and maximum ten temporarily exceed ten?**

Yes. Across three AZs with maxUnavailable one, the default update can temporarily add up to six to both desired and maximum. Check quotas and subnet capacity first.

**16. Every Pod is healthy. Why did EKS report PodEvictionFailure?**

All three payment replicas can be Ready while minAvailable three leaves zero budget. Check the affected node, scale safely to four Ready replicas and retry after confirming one allowed disruption.

**17. Are the two force flags equivalent?**

No. EKS force can bypass PDBs. Kubectl drain force addresses unmanaged Pods. Kubectl drain disable-eviction bypasses the Eviction API.

**18. A replacement EC2 instance passes status checks but never appears in Kubernetes. What first?**

Compare old and new launch templates. Inspect nodeadm, cloud-init, kubelet and runtime logs. Test DNS and TCP 443 from that worker, then verify the node role and cluster access mapping.

**19. Does an ordinary Linux AMI automatically join EKS?**

No. It must have working node components and cluster configuration. On AL2023 I verify nodeadm metadata, endpoint, CA and service CIDR.

**20. A worker registers but stays NotReady. What changes in your investigation?**

Registration succeeded. Inspect node conditions, kubelet, runtime, aws-node logs, CNI permissions and subnet IP availability.

### Round 3 • Networking and Jenkins

**21. A public endpoint allows all IPv4 addresses. Why does a private worker time out?**

The allowlist does not supply an egress route. Enable private Kubernetes API access or supply an appropriate public NAT path.

**22. Is an EKS interface VPC endpoint sufficient for kubelet registration?**

No. It exposes AWS management operations. Kubelet needs the Kubernetes cluster endpoint itself.

**23. Why does ECR need S3 in a network without internet egress?**

ECR image layers are stored in S3. Check the ECR API and registry endpoints plus the S3 gateway endpoint, routes and permissions.

**24. Why can my laptop update kubeconfig but not list nodes?**

The CLI can retrieve cluster metadata through the AWS management API. The laptop still needs a route to the private cluster API. Test from the actual client and distinguish timeouts from authorization errors.

**25. How can I deploy from the office without VPN or Direct Connect?**

Use SSM Run Command to invoke a restricted deployment document on a private managed host and watch the result. A VPC agent works if it can reach Jenkins. GitOps works if the in-cluster controller can retrieve the approved desired state.

**26. Does a WebSocket agent solve an unreachable private Jenkins controller?**

No. WebSocket can share the HTTPS listener. The agent still needs a network path, DNS and trusted TLS to the controller.

**27. Jenkins can list Pods but cannot create Deployments. What do you do?**

Check the actual role and context. Test create and patch on deployments.apps. Grant only the required namespace permissions through an access entry group and RoleBinding. Verify production succeeds and staging remains denied.

**28. Would a ClusterRoleBinding be appropriate for production-only deployment?**

Use a RoleBinding in production. A ClusterRole may be referenced from that binding to reuse rules. Verify other grants do not widen access.

### Personal revision checklist

- [ ] Calculate allowed disruptions using Ready replicas without looking at the formula.
- [ ] Explain who creates a Pod, who schedules it and who restarts a container.
- [ ] Diagnose a successful drain followed by a Pending Pod.
- [ ] Explain why EBS RWO can block a second replica.
- [ ] Compare NodeCreationFailure with PodEvictionFailure in 30 seconds.
- [ ] Draw the two API paths for update-kubeconfig and kubectl.
- [ ] Explain one private Jenkins deployment design and its remaining connectivity requirement.
- [ ] Read the RoleBinding aloud and identify who can do what and where.

## Official references

- [Kubeadm cluster upgrades](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/) · [Worker upgrades](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/upgrading-linux-nodes/) · [Version skew](https://kubernetes.io/releases/version-skew-policy/)
- [Operating etcd](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/) · [etcd failure modes](https://etcd.io/docs/v3.6/op-guide/failures/) · [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) · [Drain flags](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_drain/) · [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) · [Volume access modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [EKS upgrades](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html) · [Managed node update phases](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-update-behavior.html) · [EKS troubleshooting](https://docs.aws.amazon.com/eks/latest/userguide/troubleshooting.html)
- [Node role](https://docs.aws.amazon.com/eks/latest/userguide/create-node-role.html) · [Launch templates](https://docs.aws.amazon.com/eks/latest/userguide/launch-templates.html) · [AL2023 initialization](https://docs.aws.amazon.com/eks/latest/userguide/al2023.html)
- [Private clusters](https://docs.aws.amazon.com/eks/latest/userguide/private-clusters.html) · [Cluster API access](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html) · [EKS PrivateLink](https://docs.aws.amazon.com/eks/latest/userguide/vpc-interface-endpoints.html) · [Security groups](https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html)
- [Access entries](https://docs.aws.amazon.com/eks/latest/userguide/creating-access-entries.html) · [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) · [Jenkins agents](https://www.jenkins.io/doc/book/security/services/) · [SSM Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)

