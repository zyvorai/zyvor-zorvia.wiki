# Related Projects

Zorvia is the Kubernetes-side VM platform in the Zyvor family. The migration path into it:

```mermaid
flowchart LR
  CH[Chimera<br/>simulator] -.simulates.-> SRC
  SRC[Nutanix / vSphere] --> TR[Transiva<br/>exports, dashboard]
  TR --> H2[h2kvm<br/>fix / convert]
  H2 --> GK[guestkit<br/>inspection engine]
  H2 --> KV[libvirt / KubeVirt]
  KV --> ZV[Zorvia<br/>operate]
```

| Project | Role | Link |
|---|---|---|
| Chimera | Simulator. The repo's Nutanix exit guide ran against Chimera's Nutanix simulator, not a real Nutanix cluster. | https://github.com/zyvorai/chimera |
| Transiva | Exports from Nutanix (Prism v4) and vSphere; dashboard. | https://github.com/zyvorai/zyvor-transiva |
| h2kvm | Fixes and converts disks, can deploy to KubeVirt. Zorvia can run h2kvm import Jobs (Experimental, needs `ZORVIA_H2KVM_IMAGE`; h2kvm is licensed separately). | https://github.com/zyvorai/h2kvm |
| guestkit | Guest inspection engine; Zorvia pins the GuestKit-based Zyvor guest agent (v1.2.5) and uses it in `rescue-agent`. | https://github.com/zyvorai/guestkit |
| Kryton | Machine/Windows workload control plane; backs Zorvia's Create VM Windows wizard when `KRYTON_URL` is set. | https://github.com/zyvorai/zyvor-kryton |
| Machina | Machines/platform side of the family. Not referenced in this repo, so no detail here. | https://github.com/zyvorai/zyvor-machina |
| Zorvia | This repo: KubeVirt VM platform (CLI, TUI, web console, one API). | https://github.com/zyvorai/zyvor-zorvia |
| Kairon | Kubernetes side, alongside Zorvia. Not referenced in this repo, so no detail here. | https://github.com/zyvorai/zyvor-kairon |

Notes:

- The README links h2kvm and guestkit as `zyvor-h2kvm` / `zyvor-guestkit`; the links above follow the repo names given for this wiki. Check them before relying on them.
- The tested end-to-end path (`docs/leave-nutanix.md`): `hyperexport` (Transiva) -> `h2kvmctl` -> containerDisk -> KubeVirt, Zorvia lists and manages the VM. Result on one Ubuntu 24.04 run against the simulator: 7 of 7 stages, 747 s. Not covered: a real Nutanix cluster, Windows, UEFI, multi-disk or large VMs.
- Atlas (storage control plane) is also integrated optionally via `ATLAS_URL`.
