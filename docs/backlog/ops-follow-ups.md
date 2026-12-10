# Operations follow-ups

## Alerting

Alertmanager on monitoring-01 pushes alerts to ntfy.sh (deployed 2026-12-10; see
[pve-01-host.md](../runbooks/pve-01-host.md#alerts)). Rules exist for NVMe health and
TrueNAS pools; further guest- and host-level alert rules are planned.

## Status page

The page is only as fresh as the last manual run. To make it self-updating, run the
script on a schedule *on monitoring-01* (systemd timer, every 1–2 min). Deliberately
deferred because it requires a new trust edge — monitoring-01 would need an SSH key
authorized on `root@pve-01`. When doing it:

- use a dedicated key, restricted in `authorized_keys` (`from=`, ideally
  `command=` wrappers), not the general homelab key
- add SSH `ControlMaster` reuse — the script opens ~10 sequential SSH connections
  per run
- deploy the timer + key via the monitoring role so it stays in code

## Network

- Consider moving Proxmox host to VLAN 23 (UniFi management network) long-term for cleaner separation between hypervisor management and workloads

## k3s

| Decision | Value | Reason |
|---|---|---|
| Future storage tier | TrueNAS + democratic-csi | Spare 512 GB SATA SSD; replaceable data only (TrueNAS is a VM on the same host) |

## Guest backups

| Item | Follow-up |
|---|---|
| Other guest backups | VM 203 is backed up weekly to TrueNAS; other guest disks are not. See [pve-01-backups.md](../runbooks/pve-01-backups.md). |
