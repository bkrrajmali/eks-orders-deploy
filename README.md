# eks-orders-deploy

**How** the eks-orders services run on EKS: the Helm chart, per-service values and the namespace RBAC.
The application code and its CI live in [eks-orders-platform](https://github.com/bkrrajmali/eks-orders-platform).
The cluster itself comes from [terraform-aws-eks-platform](https://github.com/bkrrajmali/terraform-aws-eks-platform).

```
helm/
  microservice/              one generic chart used by both services
    templates/               deployment (probes, resources, rolling update, preStop), service,
                             ingress (ALB), servicemonitor (Prometheus), hpa
    values.yaml              defaults
  values/
    orders-api.yaml          port 8000, public ALB ingress, HPA 2-5, OTel settings
    inventory-api.yaml       port 8080, internal only, ADOT Java agent settings, fault switches
k8s/
  deployer-rbac.yaml         namespace "shop" + Role/RoleBinding for group "shop-deployers"
                             (the CI deploy role's only permissions in the cluster)
```

## How a deploy uses this repo

The app repo's pipeline (stage **3 · Deploy**):
1. checks out this repo at `main`
2. runs `helm upgrade --install <service> helm/microservice -f helm/values/<service>.yaml --set image.tag=<git-sha>`

The image tag comes from the app repo. Everything else comes from here, and the Helm release records which commit of this repo was used.

## Changing chart or values

1. Open a PR here and merge it to `main`.
2. Redeploy the affected service: **eks-orders-platform → Actions → orders-api (or inventory-api) → Run workflow**.
   The image already exists, so stage 2 reuses it. Only the new chart/values are rolled out.

## One-time cluster setup (as cluster admin, from your desktop)

```bash
aws eks update-kubeconfig --name demoeks --region us-east-1
kubectl apply -f k8s/deployer-rbac.yaml
```

## Check the chart locally

```bash
helm lint helm/microservice -f helm/values/orders-api.yaml --set image.repository=x
helm template orders-api helm/microservice -f helm/values/orders-api.yaml --set image.repository=x
```
