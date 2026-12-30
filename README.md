# platform-tools

Everything a Kubernetes cluster needs around the apps: autoscaling, monitoring, logging, secrets and a sample app, managed from Git with Flux CD and Kustomize. Built for a personal Amazon EKS cluster.

## Architecture

```mermaid
flowchart LR
  dev[Change merged to main] --> repo[(This repository)]
  dev --> gha[GitHub Actions<br/>build, Trivy scan]
  gha --> ecr[(Amazon ECR)]
  repo --> flux[Flux CD]
  subgraph eks[Amazon EKS]
    flux --> karpenter[Karpenter]
    flux --> logging[Fluent Bit → Elasticsearch → Kibana]
    flux --> sealed[Sealed Secrets]
    flux --> thanos[Thanos]
    flux --> app[Sample app<br/>behind Istio with TLS]
    prom[Prometheus] --> thanos
    grafana[Grafana] --> thanos
  end
  ecr --> app
  thanos --> s3[(Amazon S3)]
```

## What is inside

| Folder | What it does |
|---|---|
| [`karpenter/`](karpenter) | Adds and removes worker nodes automatically |
| [`eks-monitoring/`](eks-monitoring) | Prometheus and Grafana Helm charts; Grafana's admin password comes from AWS Secrets Manager |
| [`thanos/`](thanos) | Keeps metrics long term in S3 and queries them in one place |
| [`efk-logging/`](efk-logging) | Collects logs with Fluent Bit into Elasticsearch and Kibana |
| [`otel-tracing/`](otel-tracing) | Learning example, not deployed: OpenTelemetry Collector with tail sampling and a queue on disk |
| [`sealed-secrets/`](sealed-secrets) | Stores encrypted secrets safely in Git |
| [`portfolio/`](portfolio) | Two-service sample app: Helm charts, Istio gateway, automatic TLS, build and scan pipeline |

## How a change reaches the cluster

1. A change is merged to `main`.
2. Flux CD notices it and applies it. Kustomize overlays hold the settings for each environment.
3. For the sample app, GitHub Actions builds the images, stops on critical Trivy findings and pushes to Amazon ECR.

Prometheus and Grafana are installed by a [GitHub Actions workflow](.github/workflows/deploy-platform-tools.yaml) with Helm.

## Automated checks

[`checks.yaml`](.github/workflows/checks.yaml) needs no cloud access. It lints and renders every Helm chart, builds every Kustomize folder, blocks committed secrets and reports risky settings.

## Monitoring in action

![Grafana cluster overview dashboard](docs/grafana-cluster-overview.png)

The Prometheus and Grafana charts from this repository, watching the sample app.

## Sample app

![Sample portfolio site](docs/portfolio-site.png)

## Status

The AWS environment is turned off, so the deploy pipelines are skipped. The sample site is hosted on [GitHub Pages](https://moathsalman96.github.io/platform-tools/). The cluster itself is built with Terraform in [Infra-Platform-Business-Tools](https://github.com/moathsalman96/Infra-Platform-Business-Tools). AWS account numbers here are placeholders (`123456789012`).
