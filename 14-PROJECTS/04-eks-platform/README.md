# Project 4 — EKS Platform with GitOps and Observability

## Outcome
Build a small Kubernetes platform on Amazon EKS with managed node groups or a deliberate compute choice, workload identity, GitOps reconciliation, metrics/logs and controlled upgrades.

## Architecture decisions
Use private worker nodes where practical; expose applications through AWS Load Balancer Controller and an ingress/load-balancing design. Use EKS access entries or the currently supported access-management mechanism. Prefer EKS Pod Identity or IRSA for workload AWS permissions. Do not distribute node credentials to pods.

## Build sequence
1. Define cluster version, Region, VPC/subnets, endpoint access policy, control-plane logging and node sizing.
2. Create cluster and node capacity using Terraform or eksctl; pin tool/provider versions.
3. Configure cluster authentication/RBAC and least-privilege admin access. Test a non-admin identity.
4. Install core add-ons and verify compatibility with the selected Kubernetes version.
5. Configure Pod Identity/IRSA for one workload; prove it can access only one required AWS resource.
6. Install metrics-server and Prometheus/Grafana or an AWS observability option. Add log collection with retention.
7. Install a GitOps controller such as Argo CD or Flux. Store desired manifests in Git; separate application and platform ownership.
8. Deploy a sample app with requests/limits, probes, disruption budget, resource quotas and network policy where supported by the chosen CNI.
9. Test pod failure, node drain, rollout rollback, autoscaling and Git revert.
10. Document cluster upgrade and add-on compatibility process before attempting an upgrade.

## Validation and safety
Capture kubectl get nodes/pods, workload identity test, GitOps sync state, dashboard, alert test and rollout/rollback evidence. Never commit kubeconfig, tokens or secrets. Use external secret integration or Kubernetes Secrets encrypted at rest with appropriate controls.

## Cost and cleanup
EKS cluster-hours, EC2/Fargate, load balancers, NAT, EBS, logs and transfer incur costs. Delete workloads and load balancers first, then node groups and cluster, then supporting network resources. Verify all billable resources are removed.