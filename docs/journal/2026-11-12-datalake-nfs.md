# TrueNAS datalake — NFS for k3s-01 and the MacBook (2026-11-12)

> State as of 2026-11-12, not maintained.

## Context

The first data-processing benchmark ran on 2026-10-31 (Spark Operator and single pods on k3s-01, plus the same engines in colima on the MacBook). Its inputs were rsynced copies on each machine; k3s used hostPath under `/srv/data-processing` on the VM disk, which lives on the pve-01 NVMe. Goal: one copy of the data on TrueNAS, outputs off the NVMe, storage every node can reach.

## What was built

All TrueNAS changes are manual (UI/API); nothing here is in Terraform or Ansible.

| piece | setting |
|---|---|
| `spinners-01/datalake` | parent dataset: `recordsize=1M`; `lz4` and `atime=off` inherited from the pool |
| `…/datalake/data-samples` | `sync=standard`, owner `501:3002` (`mac-user` = the Mac's UID), mode 755, no snapshots (rebuildable from public sources) |
| `…/datalake/job-outputs` | `sync=disabled` (scratch), owner `185:185` (`spark`), no snapshots |
| local users | `spark` 185/185, `mac-user` 501/3002; no password, shell or SMB |
| NFS shares | one per dataset; hosts `*.*.*.*` (k3s-01), `*.*.*.*` (Mac Wi-Fi), `*.*.*.*` (Mac dock); root squashed; v3 + v4; non-root mounts off |
| `job-outputs` share | Mapall `spark` (`all_squash`, anonuid/gid 185) |

Clients:

- **k3s-01:** static PV/PVCs `datalake-samples` (ROX, `readOnly`) and `datalake-outputs` (RWX), `nfsvers=4.2,hard`, `Retain` (manifest kept in the separate data-processing project). Pods mount them at `/work/data-samples` and `/out`. The uv cache moved to `/var/cache/engines/uv`; `/srv/data-processing` was deleted (16 GB; `/` went from 24 to 8.8 GB used).
- **MacBook:** autofs (`/etc/auto_datalake` + one line in `/etc/auto_master`) mounts both shares under `/System/Volumes/Data/datalake/` with `vers=4,resvport,hard,nosuid`. colima gets that path as a second virtiofs mount; compose binds it at `/work/data-samples` (ro) and `/out`.
- All four datasets (`rees46`, `rees46_multicategory`, `puffy`, `ednet`) live only on TrueNAS now; the local Parquet copies were deleted after a checksum comparison and `validate.py` passes.

## Measured

Sequential read of an 8.60 GB topic from k3s-01 (page cache dropped each run):

| TrueNAS ARC | throughput |
|---|---|
| cold (ARC capped at 1 GiB via `zfs_arc_max`, then restored to `15701917696`) | 290 MB/s |
| warm | 1.74–1.82 GB/s |

k3s-01 and TrueNAS share `vmbr0`, so warm reads exceed the 2.5 GbE line rate; only the Mac goes over the physical link.

## Gotchas

- **TrueNAS refuses clients on ports ≥ 1024** (`secure` export default). macOS NFSv4 mounts use an unprivileged port even under `sudo` unless `resvport` is given: the error is `Operation not permitted`, and the TrueNAS log shows the high port (`rpc.mountd ... from "*.*.*.*:49943"`).
- **colima's vz NAT rewrites the source port**, so Docker NFS volumes inside the VM are refused the same way. Options weighed: Mac automount + virtiofs (chosen; works on both Wi-Fi and dock), bridged VM via socket_vmnet (bridges one interface, breaks when switching), "Allow non-root mount" on TrueNAS (global; would also loosen `media`, which is exported to all of `*.*.*.*/24` with `no_root_squash`).
- **Every Mac write arrives as UID 501**, whatever user the container runs as, because the Mac's mount performs the I/O. Pods write as 185, so each side could not write into the other's 755 folders. A default ACL did not help: macOS sends modes already reduced by its umask. Mapall `spark` on the share fixed it.
- **Stale NFS file handle:** a file replaced by rename on one client gives `ESTALE` on another client holding a cached handle; reopening the path clears it.
- **AppleDouble files:** a Mac process that sets extended attributes leaves `._name` files on the share (one came from a shell `mkdir`). Container writes through virtiofs produced none. `._SUCCESS.crc` in Spark output is Hadoop's checksum file, not AppleDouble.
- `du` on the share counts hardlinked files once, so `_views/rees46_combined` makes `rees46*` look ~1 MB.
- macOS upgrades may reset `/etc/auto_master`; repeat the automount step (documented in the separate data-processing project).

## Follow-ups

- Spark shuffle/spill still writes to the k3s-01 VM disk (pve-01 NVMe); planned: a dedicated SATA SSD.
- The TrueNAS configuration above exists only here; add a `datalake` section to [truenas-vm.md](../runbooks/truenas-vm.md) if it needs to be rebuilt.
