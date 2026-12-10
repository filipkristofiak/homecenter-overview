# Unattended security updates on pve-01 guests (2026-12-10)

> State as of 2026-12-10, not maintained. Role: `ansible/roles/unattended_upgrades`.

## Context

A status check found a sizeable backlog of pending security updates (from node exporter's `apt_upgrades_pending`) on pve-01 and on every LXC guest. The two VMs had no security backlog but were waiting for a reboot.

Nothing in the repo ran updates. The LXCs (Proxmox Debian template) had no `unattended-upgrades` package; the two VMs (Debian genericcloud image) shipped it enabled with the package default, which also takes point releases. That is why they had no security backlog but were waiting for a reboot.

## What was built

New role `unattended_upgrades`:

- installs `unattended-upgrades`;
- `/etc/apt/apt.conf.d/20auto-upgrades`: daily list refresh and upgrade run (`apt-daily.timer` / `apt-daily-upgrade.timer`);
- `/etc/apt/apt.conf.d/52unattended-upgrades-local`: `#clear Unattended-Upgrade::Origins-Pattern;` followed by the single pattern `origin=Debian,codename=${distro_codename}-security,label=Debian-Security`, and `Automatic-Reboot "false"`.

The `#clear` directive is needed because apt config lists append: without it the package default `label=Debian` point-release pattern from `50unattended-upgrades` would stay in effect.

The role is listed in every guest playbook (`homeassistant`, `jellyfin`, `monitoring`, `nut-server`, `k3s`) so rebuilds get it, and in the new `playbooks/unattended-upgrades.yml` (all of `pve_lxc`) for applying it alone. Applied with `ansible-playbook playbooks/unattended-upgrades.yml`, after a `--check --diff` run.

## Decisions

- **Security archive only.** Point releases, the Docker repo and other third-party repos stay manual. Docker updates restart containers, which should happen at a chosen time.
- **pve-01 excluded.** Proxmox requires `apt full-upgrade`, and kernel or ZFS updates need a planned host reboot that takes every guest down.
- **No automatic reboot.** `node_reboot_required` in Prometheus shows which guests are waiting for one.
- **The VMs changed behaviour:** homeautomation-01 and k3s-01 previously also took point releases and now take security updates only, like the LXCs.

## Verified

- On all five guests, `apt-config dump Unattended-Upgrade::Origins-Pattern` returns only the security pattern, and `apt-daily-upgrade.timer` is enabled.
- `unattended-upgrade --dry-run -d` on nut-01: `Allowed origins are: origin=Debian,codename=bookworm-security,label=Debian-Security`; the upgrade list contains the expected security packages and no Docker or `containerd` packages.

## Gotchas

- Upgraded libraries are not picked up by running processes until those services restart; `needrestart` is not installed.
- The existing backlog on the LXCs is installed at the next `apt-daily-upgrade.timer` run, not when the role is applied.

## Follow-ups

- pve-01: manual `apt full-upgrade` and reboot in a maintenance window (done the same day, see [upgrade journal](2026-12-10-pve-01-upgrade-9.3.md)).
- Reboot homeautomation-01 and k3s-01 (`node_reboot_required = 1`).
- Docker and point-release updates on the guests remain a manual task.
