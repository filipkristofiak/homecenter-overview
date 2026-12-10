# pve-01 NVMe metrics — two collectors writing one file (2026-12-10)

> State as of 2026-12-10, not maintained. Runbook: [pve-01-host.md](../runbooks/pve-01-host.md#nvme-collector).

## Symptom

A routine status check showed `tools/pve/status.py` reporting the pve-01 NVMe as **health CRITICAL** with `spare 0%`, plus a second drive line `?` at 0°C. Prometheus had no alerts firing, and the drive's raw values were healthy.

## Cause

Two systemd timers on pve-01 wrote `/var/lib/prometheus/node-exporter/nvme.prom`:

| timer | source | interval | metric names |
|---|---|---|---|
| `nvme-metrics.timer` | `pve_host` role (`nvme-metrics.j2`) | 5 min | `nvme_percentage_used_percent`, `nvme_available_spare_percent`, `nvme_written_bytes_total`, … |
| `prometheus-node-exporter-nvme.timer` | Debian `prometheus-node-exporter-collectors`, pulled in with `prometheus-node-exporter` by the `node_exporter` role | 15 min | upstream names: `nvme_percentage_used_ratio`, `nvme_available_spare_ratio`, `nvme_nvmecli`, … |

The last writer won. Over one hour Prometheus held 183 samples in our format and 57 in Debian's, so for about 4 minutes out of every 15:

- `status.py` found none of its expected names. Missing values defaulted to 0, `spare 0% <= threshold + 5` evaluated true, and it printed CRITICAL. The `?` line was Debian's `nvme_nvmecli`, which has no `device` label.
- The alert rules `NvmeWearHigh` and `NvmeSpareLow` (`alerts.yml.j2`, `*_percent` names) had no input series, so they could not fire during those windows.

## Fix

`pve_host` now stops and disables `prometheus-node-exporter-nvme.timer`, then masks it. The package stays installed because its `apt` and `smartmon` collectors are still in use. On guests the Debian NVMe collector is left alone: they have no NVMe and nothing else writes `nvme.prom` there.

Applied with `ansible-playbook playbooks/pve-host.yml`; a second run reported `changed=0`.

## Verified

- `systemctl is-enabled` → `masked`, `is-active` → `inactive`; `nvme.prom` contains no `_ratio` series.
- `status.py`: `nvme0n1 *** · health OK · wear 1% · 38°C · spare 100% · 0 media errs · 3.4 TB / 160 TBW written`.
- Prometheus returns only the `*_percent` series the rules use.

Drive state at the time: 1538 power-on hours, 2 unsafe shutdowns, 7-day max temperature 41°C.

## Gotchas

- **Mask after stopping, not in one step.** A single Ansible `systemd` task with `state: stopped` and `masked: true` masks first. systemd then logs `Unit to trigger vanished` and leaves the timer `failed`, which node exporter reports as a failed unit. The role uses two tasks. Tested by unmasking and re-enabling the timer on pve-01 and re-running the playbook.
- Installing `prometheus-node-exporter` from Debian also installs its Recommends, `prometheus-node-exporter-collectors`. Any textfile written by the repo must not reuse one of that package's names (`apt.prom`, `nvme.prom`, `smartmon.prom`, …).

## Follow-ups

- Alerts are still only visible in Prometheus; there is no Alertmanager or notification route.
- `openipmi.service` (all hosts) and `nvmf-autoconnect.service` (LXCs) are failed units with no hardware behind them; masking them would make real failures stand out.
