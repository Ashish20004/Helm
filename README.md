# Deploying Kubernetes Manifests with Helm

This repo holds the Helm chart I use to deploy our Kubernetes manifests. The manifests sit in the chart's `templates/` folder, and anything that changes between environments, like replicas, image tags, or resource limits, lives in a separate values file. So there's one chart for everything, and switching environments just means picking a different values file.

## What's in here

> Rename things below if your layout is different.

```
helm/
├── Chart.yaml          # Chart name and version
├── values.yaml         # Default values
├── values-dev.yaml     # Dev overrides
├── values-prod.yaml    # Prod overrides
└── templates/          # Manifests with {{ .Values.* }} placeholders
    ├── deployment.yaml
    └── service.yaml
```

## Before you start

You'll need:

- A running Kubernetes cluster
- `kubectl` set up to talk to it
- Helm 3 (check with `helm version`)

## How to use it

Run everything from the root of the repo, and swap `myapp` for whatever you want to call your release.

**Check your work first.** These two commands don't touch the cluster:

```bash
helm lint helm
helm template myapp helm -f helm/values-dev.yaml
```

**Deploy or update.** The same command handles both the first install and later updates:

```bash
# Dev
helm upgrade --install myapp helm -f helm/values-dev.yaml -n dev --create-namespace

# Prod
helm upgrade --install myapp helm -f helm/values-prod.yaml -n prod --create-namespace
```

**Change one value on the fly**, for example the image tag:

```bash
helm upgrade --install myapp helm -f helm/values-prod.yaml --set image.tag=1.4.2 -n prod
```

**See what's running:**

```bash
helm list -n prod
helm status myapp -n prod
helm get values myapp -n prod
kubectl get pods -n prod
```

**Something went wrong? Roll back:**

```bash
helm history myapp -n prod
helm rollback myapp 1 -n prod
```

**Take it down:**

```bash
helm uninstall myapp -n prod
```

## Which values get used

Helm always starts with `values.yaml`. If you pass a file with `-f`, it's applied on top, and anything you pass with `--set` wins over both. If you don't pass `-f`, only `values.yaml` is used.

## A few things to keep in mind

- Don't commit real secrets to the values files.
- Use a specific image tag instead of `latest`.
- Run `helm lint` and `helm template` before every deploy.
