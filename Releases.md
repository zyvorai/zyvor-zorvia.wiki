# Releases

Latest tag: **v0.7.4** (2026-10-17). At the time of writing its release workflow run was still queued, so I could not confirm that the v0.7.4 image and binaries are published. The release workflow triggers on `v*` tags and runs on self-hosted runners.

The local checkout I read was at a commit after v0.7.3 whose `Cargo.toml` still says 0.7.3; v0.7.4 notes below come from the tagged `CHANGELOG.md` (via git).

| Version | Date | Highlights (from CHANGELOG) |
|---|---|---|
| 0.7.4 | 2026-10-17 | Docs and CI housekeeping, no functional changes. Leaving-Nutanix guide; documented ignore for RUSTSEC-2023-0071 (`rsa`, only via jsonwebtoken, no RSA private-key operations). |
| 0.7.3 | 2026-10-17 | Fixed the container image shipping a stub binary that exited at once. linux-arm64 release binaries dropped. 0.7.1 and 0.7.2 images are unusable. |
| 0.7.2 | 2026-10-17 | Two snapshot-retention tests skip when the cluster has no snapshot API. 0.7.1 was tagged but never published. |
| 0.7.1 | 2026-10-16 | Release workflow on self-hosted runners; no macOS binaries. Security: rustls 0.23.46, guestkit pin, docs-site npm CVEs, hash-pinned CI pip. |
| 0.7.0 | 2026-10-16 | MCP server (`POST /api/mcp`, `zorvia mcp`), off by default. |
| 0.6.0 | 2026-10-16 | Envoy Gateway replaces nginx; `remote-deploy.sh --image` and `--bootstrap`; released image now includes the web console; image name corrected to `ghcr.io/zyvorai/zorvia`. |
| 0.5.0 | 2026-10-11 | Hardening: 512 MB VMs, repeated snapshot reverts, clearer 409/422 errors, Create wizard fix, bcrypt off the async workers, Golden Images page via Kryton. |
| 0.4.0 | 2026-10-03 | Production-platform release: verified S3 backups and restore, namespace allow-lists, HA with PostgreSQL (Beta), guest agent, GPU/SR-IOV (Experimental). Breaking: nested CLI subcommands. |

Full text: `CHANGELOG.md` in the repo. Upgrade notes: `docs/UPGRADE.md`.
