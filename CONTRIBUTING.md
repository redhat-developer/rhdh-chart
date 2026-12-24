# Contributing

## Checklist

Before making a contribution to the charts in this repository, you will need to ensure the following steps have been done:

- Run `helm template` on the changes you're making to ensure they are correctly rendered into Kubernetes manifests.
- Lint tests have been run for the Chart using the [Chart Testing](https://github.com/helm/chart-testing) tool and the `ct lint` command.
- Chart tests run on a Kind cluster where NetworkPolicies are enforced. KinD's default CNI ignores NetworkPolicies, so CI disables it and installs Calico via [`hack/install-calico.sh`](./hack/install-calico.sh). To reproduce `ct install` locally, create the cluster with default CNI disabled (`networking.disableDefaultCNI: true`, `networking.podSubnet: "192.168.0.0/16"`) and run the script before `ct install`. Note that `ct install` uses the chart's default values; if those reference an image that is not yet published (e.g. a newly introduced default), the Kind install fails until the image is published. For the default `dynamicPlugins.initContainer.image` (`quay.io/rhdh-community/rhdh-plugin-installer:latest`), note that older builds of the image lack the Go CLI: a successful pull is not enough and the container fails at start, and nodes keep an older pulled image until the next pod start with an updated reference (`image.pullPolicy: Always` or a digest pin) while `image.pullPolicy` is `IfNotPresent`. Sequence the publishing change before the chart PR, and never mask the gate by forcing a fallback image in CI.
- For the [rhdh](./charts/rhdh) chart, run `./hack/assert-rendered-values.sh` (after `helm dependency build charts/rhdh`) to check that every rendered image honours `global.imageRegistry` and that the dynamic plugins volume honours the StorageClass settings. CI runs it too.
- For each Chart updated, version bumped in the corresponding `Chart.yaml` according to [Semantic Versioning](http://semver.org/).
- For each Chart updated, ensure variables are documented in the corresponding `values.yaml` file and the [pre-commit](https://pre-commit.com/) hook has been run with `pre-commit run --all-files` to generate the corresponding `README.md` documentation. The [pre-commit Workflow](./.github/workflows/pre-commit.yaml) will enforce this and warn you if needed.
- JSON Schema template updated and re-generated the raw schema via the `pre-commit` hook.
- [ ] If you updated the [orchestrator-infra](./charts/orchestrator-infra) chart, make sure the versions of the [Knative CRDs](./charts/orchestrator-infra/crds) are aligned with the versions of the CRDs installed by the OpenShift Serverless operators declared in the [values.yaml](./charts/orchestrator-infra/values.yaml) file. See [Installing Knative Eventing and Knative Serving CRDs](./charts/orchestrator-infra/README.md#installing-knative-eventing-and-knative-serving-crds) for more details.

## Sync Lightspeed Core vendored config files

The Lightspeed Core config files under [`charts/rhdh/files/intelligent-assistant`](./charts/rhdh/files/intelligent-assistant) are synced from the upstream [redhat-developer/rhdh-intelligent-assistant-configs](https://github.com/redhat-developer/rhdh-intelligent-assistant-configs) repository by [`hack/sync-lightspeed-configs.sh`](./hack/sync-lightspeed-configs.sh).

Use the default upstream branch:

```bash
./hack/sync-lightspeed-configs.sh
```

Sync from a release branch or a tag:

```bash
./hack/sync-lightspeed-configs.sh --ref release-1.9
./hack/sync-lightspeed-configs.sh --ref v0.5.0
```

Verify the vendored files are already in sync without writing changes:

```bash
./hack/sync-lightspeed-configs.sh --ref main --check
```

The script copies the upstream `lightspeed-stack.yaml` and `rhdh-profile.py` files into [`charts/rhdh/files/intelligent-assistant`](./charts/rhdh/files/intelligent-assistant). The RHDH chart does not vendor a Lightspeed Core `secret.yaml`; supply provider credentials with `intelligentAssistant.existingSecret`.

After syncing, preserve the chart-specific commented `rag` block and its OKP integration TODO in `lightspeed-stack.yaml`. This temporary downstream patch means `--check` reports a difference for that file.
Choose the upstream branch or tag that matches the Lightspeed Core release you want to vendor.
