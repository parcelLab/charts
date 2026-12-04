# The parcelLab Library for Kubernetes

[![JSON](https://github.com/parcelLab/charts/actions/workflows/json.yaml/badge.svg)](https://github.com/parcelLab/charts/actions/workflows/json.yaml) [![pages-build-deployment](https://github.com/parcelLab/charts/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/parcelLab/charts/actions/workflows/pages/pages-build-deployment) [![Test](https://github.com/parcelLab/charts/actions/workflows/test.yaml/badge.svg)](https://github.com/parcelLab/charts/actions/workflows/test.yaml) [![YAML](https://github.com/parcelLab/charts/actions/workflows/yaml.yaml/badge.svg)](https://github.com/parcelLab/charts/actions/workflows/yaml.yaml)

Popular applications and helm libraries, provided by parcelLab, ready to launch
on Kubernetes using Helm.

## Usage

[Helm](https://helm.sh) must be installed to use the charts. Please refer to
Helm's [documentation](https://helm.sh/docs) to get started.

The charts are published as OCI artifacts to ECR, under
`oci://212550490986.dkr.ecr.eu-central-1.amazonaws.com/charts`. Pulling them needs an ECR login:

```sh
aws ecr get-login-password --region eu-central-1 | \
  helm registry login --username AWS --password-stdin 212550490986.dkr.ecr.eu-central-1.amazonaws.com
```

To use a chart as a dependency, reference it in your `Chart.yaml`:

```yaml
dependencies:
  - name: <chart-name>
    version: <version>
    repository: oci://212550490986.dkr.ecr.eu-central-1.amazonaws.com/charts
```

`helm dependency update` then pulls it from ECR. OCI registries have no index, so
`helm search repo` does not work. List the versions with
`aws ecr describe-images --region eu-central-1 --repository-name charts/<chart-name>`.

To install the `chart-name` chart directly:

```sh
helm install <release-name> oci://212550490986.dkr.ecr.eu-central-1.amazonaws.com/charts/<chart-name> --version <version>
```

To uninstall the chart:

```sh
helm uninstall <release-name>
```

## Development

On every merge to `main`, the Release workflow packages each chart version that
is not in ECR yet and pushes it to `oci://212550490986.dkr.ecr.eu-central-1.amazonaws.com/charts`.
It also still pushes to `gh-pages` as described in the [Helm Guide](https://helm.sh/docs/topics/chart_repository/#github-pages-example)
with the [Chart Releaser Action](https://helm.sh/docs/howto/chart_releaser_action/).
