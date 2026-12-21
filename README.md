<div align = "center">
  <img src="docs/source/assets/amberkube.svg" alt="AmberKube Logo" width="128">
  <h1>AmberKube</h1>
</div>

The first layer of stuff needed to make Kubernetes useable in a self-hosted environment.

* Low hardware requirements
* Zero upstream changes
* Maintained with AI & Bots

> **WARNING**: This project was started to understand **just how hard it is to truely maintain** your own Kubernetes-based platform. The answer so far is that __building is easy, maintaining it is hard__. It is an ongoing experiment from [James Read](https://jread.com). It is used for his various kubernetes clusters in a self hosted setup and ongoing learning. [Read more about James' self hosting here](https://blog.jread.com/posts/my-selfhosted-private-enterprise/).

You are welcome to use anything from this project, but it isn't intended as a project aimed at the general public to consume. There are many, many offerings for Kubernetes platforms that are better maintained, like https://okd.io and https://openshift.com which are better choices.

* **Documentation**: https://jamesread.github.io/AmberKube

## Architecture

<img src="docs/source/assets/architecture.png" alt="architecture">

All components are documented in the **docs**: https://jamesread.github.io/AmberKube

## Site settings

AmberKube holds no site-specific names or addresses. Flux fills them in at
apply time ([post-build variable substitution](https://fluxcd.io/flux/components/kustomize/kustomizations/#post-build-variable-substitution))
from a ConfigMap that **your site repo** provides:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-settings
  namespace: flux-system
data:
  APPS_DOMAIN: apps.example.com            # ingress hosts become <name>.<APPS_DOMAIN>
  METALLB_POOL_NAME: default               # IPAddressPool name
  METALLB_ADDRESSES: 192.168.1.240-192.168.1.250   # LoadBalancer range, required
```

| Variable | Used by | Default |
|---|---|---|
| `APPS_DOMAIN` | metrics ingresses: `prom-flux-kustomize`, `prom-nginx-metrics`, `prom-state-metrics` | `apps.example.com` |
| `METALLB_POOL_NAME` | `metallb-config` | `default` |
| `METALLB_ADDRESSES` | `metallb-config` | none: required |

Kustomizations that use them (`flux-system-apps`, `nginx`, `kube-state-metrics`,
`metallb-config`) fail to reconcile until `cluster-settings` exists, so create it
before, or alongside, bootstrapping AmberKube. Manifests that need a literal
`${...}` must carry the annotation `kustomize.toolkit.fluxcd.io/substitute: disabled`.

For the Ansible playbooks, site values live in `iac/ansible/hosts.yml`
(for example `kubeworker_bridge`, the host bridge for kubeworker VMs).

## Design goal: zero upstream changes

* Relies on upstream projects, direct from upstream source.

## Design goal: low hardware requirementsd

* Target is a single x86 VM, 4Gb/RAM, but can be scaled.
* Emphasis on using as few projects as is practical, with low resource usage.
* Targets full Fedora (not container distros like CoreOS or Talos), because it's easy to setup, manage snd debug. It's also readily available on many cloud providers.
* Helm, because of zero overhead post-install, even though it sucks for Day2.

## Anti design goals

* Designed for homelabs, not cloud providers, so won't use any specialist CSI or CNI drivers.
* Prioritize low overhead and simplicity over scale (eg, Flannel over Calico, eg Flux over Argo).
* Won't support variations - eg not Ubuntu, or Talos, or CoreOS.

## This is a No-Nonsense Open Source project

- All code in this project is Open Source (AGPL), and dependencies must use OSI approved Open Source licenses.
- No company is paying for development, there is no paid-for support from the developers.
- No separate core and premium version, no plus/pro version or paid-for extra features.
- No SaaS service or "special cloud version".
- No "anonymous data collection", usage tracking, user tracking, telemetry or email address collection.
- No requests for reviews in any "app store" or feedback surveys.
- No prompts to "upgrade to the latest version".
- No internet-connection required for any functionality.
