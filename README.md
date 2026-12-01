# Deploying Kubernetes Manifests with Helm

This repo holds the Helm chart I use to deploy our Kubernetes manifests. The manifests sit in the chart's `templates/` folder, and anything that changes between environments, like replicas, image tags, or resource limits, lives in a separate values file. So there's one chart for everything, and switching environments just means picking a different values file.

## What's in here

> Rename things below if your layout is different.

```
helm/
├── Chart.yaml          # Chart name and version
├── values.yaml         # Default values
├── values-dev.yaml     # Dev overrides 
└── templates/          # Manifests with {{ .Values.* }} placeholders
    ├── deployment.yaml
    └── service.yaml
```

## Before you start

You'll need:

- A running Kubernetes cluster
- `kubectl` set up to talk to it
- Helm 3 (check with `helm version`)


```

**Deploy or update.** The same command handles both the first install and later updates:

```bash
# Dev
helm upgrade --install nginx -f values-dev.yaml 

```

**Change one value on the fly**, for example the image tag:

```bash
helm upgrade --install nginx helm -f helm/values-prod.yaml --set image.tag=1.4.2 
```
 
**Commands 
```bash
helm list 
helm uninstall <chartname>
helm get values <chartname>

```

**HELM Rollback commands:**

```bash
helm history nginx
helm rollback nginx 1
```

**Take it down:**

```bash
helm uninstall nginx 
```

## Which values get used

Helm always starts with `values.yaml`. If you pass a file with `-f`, it's applied on top, and anything you pass with `--set` wins over both. If you don't pass `-f`, only `values.yaml` is used.


