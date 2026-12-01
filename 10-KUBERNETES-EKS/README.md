# Amazon EKS and Kubernetes — Managed Container Orchestration

## 1. Learning objectives
Understand Kubernetes architecture and EKS responsibilities, create a cluster, deploy an application, expose it, configure IAM access, autoscaling, observability, upgrades and troubleshooting.

Prerequisites: Docker, Linux, YAML, networking, IAM and kubectl basics.

## 2. What is Kubernetes?
Kubernetes is a container orchestration system. It schedules workloads, maintains desired state, restarts failed containers, provides service discovery and supports rolling deployments. Amazon Elastic Kubernetes Service (EKS) is AWS's managed Kubernetes offering: AWS manages the Kubernetes control plane; customers remain responsible for worker capacity, workloads, networking, security, upgrades and operational design.

## 3. Analogy and limitations
Kubernetes is like a fleet manager that assigns jobs to machines and checks whether the requested number of workers is running. The analogy does not cover reconciliation loops, scheduling constraints, network plugins, storage drivers or control-plane APIs.

## 4. EKS architecture
    kubectl / CI pipeline
          │ Kubernetes API
          ▼
    EKS managed control plane (API server, scheduler, controllers, etcd managed by AWS)
          │
          ├── Managed node groups (EC2)
          ├── Fargate profiles (selected Pods)
          └── Self-managed nodes / supported compute options

    Pod → CNI networking → Service → Ingress / AWS Load Balancer Controller → ALB/NLB

AWS manages the control-plane infrastructure and availability within the service design. You configure cluster access, nodes, add-ons, workload security, networking and observability.

## 5. Kubernetes building blocks
- Cluster: control plane plus worker compute.
- Node: machine that runs Pods.
- Pod: smallest deployable unit; one or more tightly coupled containers.
- Deployment: manages ReplicaSets and desired Pod replicas.
- StatefulSet: stable identity/storage patterns for stateful workloads.
- DaemonSet: one Pod per eligible node, commonly agents.
- Service: stable virtual endpoint for Pods.
- Ingress/Gateway API: HTTP routing resources; require a controller implementation.
- ConfigMap/Secret: configuration objects; Kubernetes Secrets need encryption/access controls and are not automatically a full secret-management solution.
- Namespace: logical grouping and policy boundary, not a hard security boundary alone.
- Requests/limits: scheduling and resource controls.
- HPA: adjusts Pod replicas based on metrics.
- Cluster Autoscaler/Karpenter: node capacity management options with different operating models.
- EBS CSI/EFS CSI: persistent storage integrations.

## 6. EKS networking
EKS commonly uses the Amazon VPC CNI to assign VPC IP addresses to Pods. Subnet IP capacity can become a scaling constraint. Plan cluster, node and Pod IP requirements, security groups, routes, NAT or VPC endpoints, DNS and load-balancer placement. Use private endpoint access or restricted public endpoint access according to your security design.

## 7. Cluster creation options
Use eksctl for learning, AWS Console for guided setup, Terraform/CDK for repeatable infrastructure, or approved platform automation. Choose managed node groups for managed EC2 worker lifecycle, Fargate for selected Pod workloads, or other supported compute options based on workload requirements. Check current Kubernetes version and add-on compatibility before creation.

## 8. Console/CLI lab
For a low-risk lab, use a dedicated account and Region, set a budget alert, and choose a supported cluster version. Create an EKS cluster with private worker subnets, managed node group, and required cluster IAM roles. Configure kubectl access through the supported EKS access mechanism. Deploy a small stateless app, expose it internally first, inspect Pods/Services/events, then delete the cluster and associated load balancers, volumes and networking resources.

Example commands after cluster creation:
    aws eks update-kubeconfig --region ap-south-1 --name YOUR_CLUSTER
    kubectl get nodes
    kubectl get pods -A
    kubectl create deployment web --image=nginx:stable
    kubectl scale deployment web --replicas=2
    kubectl expose deployment web --port=80 --type=ClusterIP
    kubectl get deployments,services,pods

Avoid exposing a test service as LoadBalancer unless you understand the billable load balancer it creates.

## 9. Application deployment example
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: web
      namespace: default
    spec:
      replicas: 2
      selector:
        matchLabels:
          app: web
      template:
        metadata:
          labels:
            app: web
        spec:
          containers:
          - name: nginx
            image: nginx:stable
            ports:
            - containerPort: 80
            resources:
              requests:
                cpu: 100m
                memory: 128Mi
              limits:
                cpu: 500m
                memory: 256Mi
            readinessProbe:
              httpGet:
                path: /
                port: 80
              initialDelaySeconds: 5
              periodSeconds: 10

Apply with kubectl apply -f deployment.yaml and verify rollout status and Pod events.

## 10. IAM and workload identity
Use EKS access entries or the currently supported cluster access method to grant human/automation access. Kubernetes RBAC controls Kubernetes API permissions; AWS IAM authorises AWS API access. For Pods accessing AWS services, use EKS Pod Identity or IAM Roles for Service Accounts (IRSA) as appropriate. Do not attach broad permissions to every node role.

## 11. Terraform pattern
A production EKS module should define cluster, control-plane role, worker roles, private subnets, managed node groups, cluster access, encryption, logging, add-ons and outputs. Use a maintained module or provider resources pinned to tested versions. Do not copy a large cluster module without understanding network, IAM and version inputs. Run terraform plan, review changes and protect state.

## 12. End-to-end project: production-ready service
Build a private EKS cluster across AZs, deploy a stateless API with requests/limits and readiness/liveness probes, use AWS Load Balancer Controller for ALB ingress, use Pod Identity/IRSA for S3 access, configure HPA and node autoscaling, collect logs/metrics, and deploy through CI with immutable image tags. Add disruption budgets, network policies where supported and a tested upgrade/rollback process.

## 13. Security
Use private nodes, restricted API endpoint access, least-privilege IAM, RBAC, Pod Security Standards, image scanning, signed/trusted images, secrets encryption, network policies, admission controls and audit logging. Run non-root containers, drop Linux capabilities, use read-only filesystems where possible and set resource requests/limits. Keep cluster/add-ons/Kubernetes versions supported.

## 14. Monitoring and operations
Monitor API server/control-plane logs, node CPU/memory/disk, Pod restarts, pending Pods, resource pressure, DNS, CNI IP exhaustion, HPA metrics, load-balancer target health and application SLOs. Use CloudWatch Container Insights or Prometheus/Grafana-based observability. Alert on crash loops, unschedulable Pods and node readiness.

## 15. Troubleshooting
1. kubectl Unauthorized: verify kubeconfig identity, EKS access entry/IAM mapping and AWS credentials.
2. Pods Pending: inspect describe pod events, node capacity, taints/tolerations, affinity, PVC and subnet IP availability.
3. ImagePullBackOff: verify image/tag, registry credentials, ECR permissions, network and architecture.
4. CrashLoopBackOff: inspect logs, previous container logs, probes, command/args and resource limits.
5. Service unreachable: verify selectors/endpoints, target port, NetworkPolicy, DNS and security groups.
6. ALB not provisioned: inspect AWS Load Balancer Controller logs, IAM permissions, subnet tags and Ingress annotations.
7. Node NotReady: inspect kubelet, node conditions, disk pressure, CNI and EC2 health.
8. Pods cannot call AWS API: check Pod Identity/IRSA trust, service account association and policy scope.
9. IP exhaustion: inspect subnet free addresses and VPC CNI allocation settings; plan larger/new subnets.
10. Upgrade failure: validate version skew, add-on compatibility, deprecated APIs and node group rollout.

## 16. Availability and recovery
Use multiple AZs and sufficient node capacity, replicas, PodDisruptionBudgets and topology spread constraints. Back up persistent data and Kubernetes manifests/state using suitable tools. EKS control plane is managed, but application state, cluster configuration and recovery runbooks remain your responsibility. Test node replacement, AZ loss assumptions and restore of persistent volumes.

## 17. Cost and performance
Costs include EKS cluster-hours, EC2/Fargate, EBS/EFS, load balancers, NAT/data transfer, CloudWatch logs/metrics and support features. Right-size requests, use bin packing, autoscale safely, avoid idle nodes, use Savings Plans where stable and control log retention. A cluster with no Pods may still incur control-plane and infrastructure costs.

## 18. Interview Q&A
**Q1. What does AWS manage in EKS?** Managed Kubernetes control-plane infrastructure; customer responsibilities still include worker capacity, workloads and cluster configuration.
**Q2. Pod vs container?** Pod is the Kubernetes scheduling unit and can contain one or more containers.
**Q3. Deployment vs StatefulSet?** Deployment suits stateless replicated apps; StatefulSet provides stable identity and storage ordering semantics.
**Q4. Service types?** ClusterIP internal, NodePort node-level port, LoadBalancer integration, and headless Service for direct discovery.
**Q5. HPA vs Cluster Autoscaler?** HPA changes Pod replica count; Cluster Autoscaler changes node capacity based on scheduling needs.
**Q6. IRSA/Pod Identity?** Mechanisms for assigning AWS permissions to workloads without broad node credentials.
**Q7. Why requests and limits?** Requests guide scheduling; limits cap resource usage.
**Q8. What causes Pending Pods?** Insufficient resources, constraints, taints, storage or networking/IP limitations.

## 19. Hands-on exercises
Create cluster; deploy app; expose ClusterIP; inspect events; configure HPA; attach Pod Identity for S3 read; install observability; simulate failed readiness; perform node group update; delete all lab resources.

## 20. Production checklist and glossary
Checklist: supported versions; private networking; access entries/RBAC; Pod Identity/IRSA; encrypted secrets; least privilege; resource requests/limits; probes; disruption budgets; multi-AZ; autoscaling; image scanning; audit/metrics; backup and upgrade runbook.
Glossary: EKS = Elastic Kubernetes Service; CNI = Container Network Interface; HPA = Horizontal Pod Autoscaler; RBAC = role-based access control; IRSA = IAM Roles for Service Accounts; PDB = PodDisruptionBudget.

Official docs: [EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/), [Kubernetes docs](https://kubernetes.io/docs/home/), [EKS pricing](https://aws.amazon.com/eks/pricing/), [EKS best practices](https://aws.github.io/aws-eks-best-practices/).