# Kubernetes and Amazon EKS

## Kubernetes fundamentals
A cluster schedules containers. Pods are the smallest deployable units; Deployments manage replicas; Services provide stable networking; ConfigMaps and Secrets supply configuration; Ingress/Gateway resources expose applications.

## EKS architecture
AWS manages the Kubernetes control plane; customer workloads run on managed node groups, self-managed nodes or supported serverless compute options. Plan networking, IAM, cluster access, add-ons, upgrades and observability.

## CLI lab
```bash
aws eks list-clusters --region ap-south-1
aws eks describe-cluster --name YOUR_CLUSTER --region ap-south-1
aws eks update-kubeconfig --name YOUR_CLUSTER --region ap-south-1
kubectl get nodes
kubectl get pods -A
```

Creating an EKS cluster incurs costs for cluster and compute/network resources. Use a guided lab or IaC, check current pricing, and destroy resources after validation.

## Troubleshooting
Check kubeconfig context, IAM authentication/access entries, node role, subnet IP capacity, security groups, CNI, CoreDNS, pod events, image pull permissions and resource requests/limits.

## Security
Use least-privilege IAM, RBAC, private endpoints where appropriate, network policies, secrets encryption, image scanning, admission controls and regular version upgrades.

Interview: Deployment vs StatefulSet, Service types, requests vs limits, readiness vs liveness, ClusterIP vs LoadBalancer, EKS control plane responsibility and IRSA/pod identity.

Docs: https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html
