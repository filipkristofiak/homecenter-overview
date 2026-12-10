# Hardware-less failed units masked on all hosts (2026-12-10)

> State as of 2026-12-10, not maintained. Role: `ansible/roles/node_exporter`.

## Context

Every pve-01 host carried permanently failed systemd units, so `node_systemd_unit_state{state="failed"}` was never empty and a real failure would not stand out:

| unit | failed on | why it fails | pulled in by |
|---|---|---|---|
| `openipmi.service` | pve-01, nut-01, monitoring-01, homeautomation-01, k3s-01 | `Starting ipmi drivers ipmi failed!`, no `/dev/ipmi*`: no BMC on this hardware or in guests | `ipmitool` ← `prometheus-node-exporter-collectors` |
| `nvmf-autoconnect.service` | nut-01, monitoring-01, jellyfin | `modprobe: FATAL: Module nvme-fabrics not found` inside LXCs | `nvme-cli` ← same package |

Neither IPMI nor NVMe over Fabrics is used anywhere. Both units fail once per boot and stay failed.

## What was built

In `node_exporter` (applied to every host: `node-exporter.yml` for guests, `pve-host.yml` for pve-01):

- `node_exporter_masked_units` (defaults): `openipmi.service`, `nvmf-autoconnect.service`.
- Tasks: `service_facts`, then mask each listed unit that is installed, then `systemctl reset-failed` only for units that are still failed. Masking alone keeps the old `failed` state until the next boot.

Applied with `ansible-playbook playbooks/node-exporter.yml playbooks/pve-host.yml`; the re-run reported `changed=0`.

## Signal at the time of the fix

From Prometheus (`node_systemd_unit_state{state="failed"}`, 15 s steps). Masked units drop out of node exporter's output, so their series end instead of going to 0. Failed units across all hosts went from 8 to 0.

```
                                    10:08   10:10   10:12   10:14   10:16 CET
                                   ┌─────────────────────────────────┐
pve-01            nvmf-autoconnect │················                 │
pve-01            openipmi         │████████████████                 │
nut-01            nvmf-autoconnect │███████████████  █               │
nut-01            openipmi         │███████████████                  │
monitoring-01     nvmf-autoconnect │███████████████                  │
monitoring-01     openipmi         │███████████████                  │
jellyfin          nvmf-autoconnect │███████████████                  │
jellyfin          openipmi         │···············   ·              │
homeautomation-01 nvmf-autoconnect │···············                  │
homeautomation-01 openipmi         │███████████████                  │
k3s-01            nvmf-autoconnect │···············                  │
k3s-01            openipmi         │███████████████                  │
                                   └─────────────────────────────────┘
                                                  ▲  ▲
                                                  │  └ re-test: unit unmasked + forced failed, role re-applied
                                                  └ role applied (node-exporter.yml, then pve-host.yml)

█ failed (state=1)   · reported, not failed   blank = masked, series gone   1 cell = 15 s
```

## Gotchas

- **`reset-failed` errors on units that are not failed.** The first version reset every newly masked unit; on jellyfin `openipmi` was installed but not failed, the task failed and the run stopped before `pve-host.yml`. The re-run passed only because the units were already masked, so a fresh host would hit it again. The task now checks `systemctl is-failed` first. Re-tested by unmasking jellyfin's `openipmi` (not failed) and forcing nut-01's `nvmf-autoconnect` back to failed: both were masked and only nut-01's was reset (the blips at 10:12 above).
- Same root as the [NVMe timer collision](2026-12-10-pve-nvme-timer-collision.md): `prometheus-node-exporter-collectors` and its Recommends install more than this repo uses.

## Follow-ups

- Alerting on `node_systemd_unit_state{state="failed"} == 1` is now meaningful, but there is still no notification route.
