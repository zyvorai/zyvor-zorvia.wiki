# Zorvia

Zorvia is a control plane for virtual machines on KubeVirt. One API sits behind a CLI (`zorvia`), an interactive TUI and a signed-in web console, and calls end in real Kubernetes objects (`VirtualMachine`, `VirtualMachineSnapshot`, `NetworkPolicy`, `ResourceQuota`, PVCs, DataVolumes). It is written in Rust (MSRV 1.89), ships as one binary plus one Helm chart, and is Apache-2.0.

**Latest version:** v0.7.4 (tagged 2026-10-17). See [[Releases]].

## Who it is for

Teams that already run, or plan to run, KubeVirt and want create / day-2 / access / RBAC / audit around it without hand-writing `VirtualMachine` YAML. It targets any KubeVirt cluster, not only OpenShift.

## Quickstart

```bash
git clone https://github.com/zyvorai/zyvor-zorvia.git && cd zyvor-zorvia
cargo install --path . --features web
helm upgrade --install zorvia charts/zorvia -n zorvia-system --create-namespace -f charts/zorvia/values-lab.yaml
zorvia vm create prod-db --template ubuntu-22.04 --cpus 6 --memory 16Gi --disk-size 200Gi
zorvia vm start prod-db
```

Prerequisites: Rust 1.89+, a kubeconfig, a cluster with KubeVirt (CDI optional). Details in [[Install]] and [[Usage]].

## Pages

- [[Install]] - build, Helm, one-command deploy
- [[Usage]] - CLI, API, console, MCP
- [[Configuration]] - environment variables and Helm values
- [[Architecture]] - components and data flow
- [[Releases]] - versions and highlights
- [[Troubleshooting]]
- [[Contributing]]
- [[Related-Projects]] - the Zyvor family

This wiki is a summary written from the repository. The authoritative docs are `README.md` and `docs/` in the repo; when they disagree with this wiki, trust the repo.
