# S3 Bucket: test-again

## Overview

| Property | Value |
|----------|-------|
| **Bucket Name** | `test-again` |
| **Environment** | dev |
| **Region** | us-east-1 |
| **Owner** | group:default/platform-team |
| **Created** | ${{ "" | now }} |

## Configuration

- **Versioning**: false
- **Encryption**: false
- **Public Access**: false

## Description



## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Backstage  │────▶│   GitHub    │────▶│   ArgoCD    │────▶│  Crossplane │
│  (Created)  │     │  (This Repo)│     │   (Sync)    │     │  (Provision)│
└─────────────┘     └─────────────┘     └─────────────┘     └──────┬──────┘
                                                                    │
                                                                    ▼
                                                            ┌─────────────┐
                                                            │   AWS S3    │
                                                            │   Bucket    │
                                                            └─────────────┘
```

## Files

- `manifests/s3-claim.yaml` - Crossplane S3Bucket claim
- `catalog-info.yaml` - Backstage catalog entity
- `.github/workflows/deploy-infrastructure.yaml` - Deployment workflow

## Links

- [AWS S3 Console](https://console.aws.amazon.com/s3/buckets/test-again)
- [ArgoCD Application](https://argocd.example.com/applications/s3-test-again)
- [Backstage Component](http://backstage.example.com/catalog/default/component/s3-test-again)

## Managed By

This resource is managed via GitOps:
1. Changes to this repository trigger ArgoCD sync
2. ArgoCD applies Crossplane claims to Kubernetes
3. Crossplane provisions/updates AWS resources

**Do not modify AWS resources directly!** Make changes through this repository.
