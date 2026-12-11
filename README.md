# k8s-gitops

GitOps repository for the `k8s01` cluster, managed with [Flux CD](https://fluxcd.io) and Kustomize.

## Structure

```
clusters/k8s01/        # Flux entrypoint for the cluster
  infra-sources.yaml     # Helm repositories
  infra-controllers.yaml # Infrastructure controllers
  infra-configs.yaml     # Controller configuration (CRs)
infrastructure/
  base/
    sources/             # HelmRepository definitions
    controllers/         # HelmReleases of the infra components
    configs/             # ClusterIssuer, Vault backend, MetalLB pool
  overlays/staging/      # Environment-specific patches
```

## Components

| Component | Purpose |
|---|---|
| cert-manager | TLS certificate management |
| ingress-nginx | Ingress controller |
| MetalLB | Bare-metal LoadBalancer (L2 mode) |
| local-path-provisioner | Local persistent storage |
| HashiCorp Vault | Secrets backend |
| External Secrets | Syncs secrets from Vault into Kubernetes |
| Dex | OIDC identity provider |
| Monitoring | Cluster monitoring stack |

## Layout

Sources, controllers and configs are separate Flux Kustomizations, so that CRDs installed by the controllers exist before the configs that use them.
Base manifests are shared; overlays customize them per environment.