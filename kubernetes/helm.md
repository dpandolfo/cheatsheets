# Helm Essentials

Helm is the package manager for Kubernetes. A **chart** is a versioned
bundle of templated manifests, a **release** is one installation of a
chart, and **values** are the settings that customize the templates.

## Installation and Setup

```bash
# Check the installed version
helm version

# Show the current environment (config, cache and data paths)
helm env

# Add a chart repository
helm repo add bitnami https://charts.bitnami.com/bitnami

# Refresh the local index of all repositories
helm repo update

# List configured repositories
helm repo list

# Remove a repository
helm repo remove bitnami
```

## Finding Charts

```bash
# Search the repositories you added
helm search repo nginx

# Search including pre-release versions
helm search repo nginx --devel

# Show a chart's metadata (description, version, dependencies)
helm show chart bitnami/nginx

# Show a chart's default values
helm show values bitnami/nginx

# Show a chart's README
helm show readme bitnami/nginx

# Show everything (chart, values, README, CRDs)
helm show all bitnami/nginx
```

## Installing and Upgrading Releases

```bash
# Install a chart with default values
helm install my-nginx bitnami/nginx

# Install into a namespace, creating it if needed
helm install my-nginx bitnami/nginx \
  --namespace web --create-namespace

# Override a single value
helm install my-nginx bitnami/nginx --set replicaCount=3

# Install with a values file
helm install my-nginx bitnami/nginx -f values.yaml

# Pin a chart version
helm install my-nginx bitnami/nginx --version 15.9.0

# Dry-run: render and validate without installing
helm install my-nginx bitnami/nginx --dry-run --debug

# Upgrade a release (install if it does not exist)
helm upgrade --install my-nginx bitnami/nginx -f values.yaml

# Upgrade and reuse the previous values, changing only one
helm upgrade my-nginx bitnami/nginx \
  --reuse-values --set image.tag=1.27

# Wait for all resources to become ready, with a timeout
helm upgrade --install my-nginx bitnami/nginx \
  --wait --timeout 5m

# Roll back automatically if the upgrade fails
helm upgrade --install my-nginx bitnami/nginx --atomic
```

> `--atomic` implies `--wait` and rolls the release back to the
> previous revision on failure. On a first install it uninstalls.

## Inspecting Releases

```bash
# List releases in the current namespace
helm list

# List releases in all namespaces
helm list --all-namespaces

# Show status, notes and resources of a release
helm status my-nginx -n web

# Show the values actually used by a release
helm get values my-nginx -n web

# Show all values, including chart defaults
helm get values my-nginx -n web --all

# Show the rendered manifests of a release
helm get manifest my-nginx -n web

# Show the revision history
helm history my-nginx -n web
```

## Rollback and Uninstall

```bash
# Roll back to the previous revision
helm rollback my-nginx -n web

# Roll back to a specific revision (see helm history)
helm rollback my-nginx 3 -n web

# Uninstall a release
helm uninstall my-nginx -n web

# Uninstall but keep the release history
helm uninstall my-nginx -n web --keep-history
```

## Creating and Developing Charts

```bash
# Scaffold a new chart
helm create my-chart

# Lint a chart for common mistakes
helm lint ./my-chart

# Lint with specific values
helm lint ./my-chart -f values-prod.yaml

# Render templates locally without installing
helm template my-release ./my-chart

# Render with values and show only one template
helm template my-release ./my-chart \
  -f values.yaml --show-only templates/deployment.yaml

# Package a chart into a .tgz archive
helm package ./my-chart

# Download a chart without installing it
helm pull bitnami/nginx

# Download and unpack it
helm pull bitnami/nginx --untar
```

A chart directory looks like this:

```text
my-chart/
  Chart.yaml          # name, version, appVersion, dependencies
  values.yaml         # default values
  templates/          # templated Kubernetes manifests
    deployment.yaml
    service.yaml
    _helpers.tpl      # reusable template snippets
  charts/             # vendored subcharts
```

## Dependencies

```yaml
# Chart.yaml
dependencies:
  - name: postgresql
    version: "15.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
```

```bash
# Download dependencies into charts/ and write Chart.lock
helm dependency update ./my-chart

# Rebuild charts/ from Chart.lock
helm dependency build ./my-chart

# List dependencies and their status
helm dependency list ./my-chart
```

## Values and Templating Tips

```yaml
# values.yaml
replicaCount: 2
image:
  repository: nginx
  tag: "1.27"
service:
  type: ClusterIP
  port: 80
```

```yaml
# templates/deployment.yaml (excerpt)
spec:
  replicas: { { .Values.replicaCount } }
  template:
    spec:
      containers:
        - name: { { .Chart.Name } }
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

- Built-in objects: `.Values`, `.Chart`, `.Release` (name, namespace,
  revision), `.Capabilities` (Kubernetes version and API versions).
- Quote string values that look like numbers or booleans
  (`tag: "1.27"`, not `tag: 1.27`).
- Use `helm template` plus `kubectl apply --dry-run=server -f -` to
  validate rendered manifests against the cluster API.
- Keep secrets out of `values.yaml` in Git; pass them at deploy time
  or use a secrets manager / External Secrets.

## Troubleshooting

```bash
# A release stuck in pending-install / pending-upgrade:
# check history, then roll back or uninstall
helm history my-nginx -n web
helm rollback my-nginx -n web

# See exactly what Helm would apply
helm upgrade my-nginx bitnami/nginx --dry-run --debug

# Diff against the live release (requires the helm-diff plugin)
helm diff upgrade my-nginx bitnami/nginx -f values.yaml

# Hooks or jobs blocking the release: inspect the namespace
kubectl get jobs,pods -n web
```

Common gotchas:

- `Error: INSTALLATION FAILED: cannot re-use a name that is still in
use` — a release with that name exists, possibly in another
  namespace; check `helm list --all-namespaces`.
- CRDs in a chart's `crds/` directory are installed once and never
  upgraded or deleted by Helm; manage CRD upgrades manually.
- Resources created by hooks or jobs are not always removed on
  uninstall; check the namespace afterwards.

## References

- [Helm documentation](https://helm.sh/docs/)
- [Chart template guide](https://helm.sh/docs/chart_template_guide/)
- [Artifact Hub](https://artifacthub.io/) — public chart registry
