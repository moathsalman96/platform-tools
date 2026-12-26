# platform-tools

Kubernetes platform tools for a personal Amazon EKS cluster, managed from Git with Flux CD and Kustomize.

| Folder | What it does |
|---|---|
| [`karpenter/`](karpenter) | Adds and removes worker nodes automatically |
| [`eks-monitoring/`](eks-monitoring) | Prometheus and Grafana, with Grafana's admin password read from AWS Secrets Manager |
| [`thanos/`](thanos) | Keeps metrics long term in S3 and queries them in one place |
| [`efk-logging/`](efk-logging) | Collects logs with Fluent Bit into Elasticsearch and Kibana |
| [`sealed-secrets/`](sealed-secrets) | Stores encrypted secrets safely in Git |
| [`portfolio/`](portfolio) | Sample two-service app with Helm charts, an Istio gateway, automatic TLS and an image build, scan and push pipeline |

## How it works

1. A change is merged to `main`.
2. Flux CD applies it to the cluster.
3. Kustomize overlays hold the settings for each environment.

Container images for the sample app are built by GitHub Actions, scanned with Trivy and pushed to Amazon ECR.

## Related

The cluster itself is built with Terraform in [Infra-Platform-Business-Tools](https://github.com/moathsalman96/Infra-Platform-Business-Tools).

AWS account numbers in this repo are placeholders (`123456789012`).
