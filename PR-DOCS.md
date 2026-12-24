# PR-Texte für hassio-ihost-addon (Review vor Anlage)

Repo: iHost-Open-Source-Project/hassio-ihost-addon
Fork: otih/hassio-ihost-addon
Stand: nach trivy-CVE-Scan der veröffentlichten Images (Z2M: 152/7 CRITICAL,
Matter Bridge: 1438/43, Flasher: 32/1)
Terminologie: HA 2026.2 nennt Add-ons „apps" — PR-Texte nutzen die
neue offizielle Bezeichnung (contributors-Glossar: im Text „app", in
Code/Config bleibt „addon").

---------------------------------------------------------------------

## PR 1: docs/network-endpoints

Titel: docs: add PRIVACY.md and SECURITY.md documenting network endpoints

Body:

During a security review of this repository (config audit plus static
analysis of the published ghcr.io images) I mapped which app
communicates with which network endpoints. I am sharing the result as
documentation so other users can configure firewall allow-lists before
installing.

Adds two files:

- **PRIVACY.md** — per-app list of outbound endpoints
  (eWeLink Smart Home → coolkit.cc/.cn cloud APIs incl. WebSocket
  dispatcher and CMS service; Dongle Flasher → firmware metadata from
  this org's GitHub repo; Z2M → local only, optional jsdelivr CSS in the
  onboarding UI; local-only apps called out as such), plus update
  endpoints (ghcr.io) and hardening recommendations.
- **SECURITY.md** — basic security policy (responsible disclosure via
  GitHub security advisories) with a pointer to PRIVACY.md.

Findings are from the currently published images; happy to adjust
wording or details if anything is inaccurate.

---------------------------------------------------------------------

## PR 2: chore/z2m-update-2.14.4

Titel: feat: release Zigbee2MQTT version 2.14.4-1

Body:

Bumps the Zigbee2MQTT app from 2.6.3-1 to 2.14.4-1, the current
upstream release (zigbee2mqtt/hassio-zigbee2mqtt), and adds the
corresponding CHANGELOG entry.

Motivation (Trivy scan of the currently published armv7 image
2.6.3-1): 152 HIGH/CRITICAL findings, including 7 CRITICAL in
runtime-relevant libraries:
- OpenSSL CVE-2026-31789 (heap buffer overflow, libssl3/libcrypto3)
- socat CVE-2026-56123 (heap overflow / RCE via SOCKS5; socat is
  exposed as the serial-over-TCP bridge on port 8485)
- BIND CVE-2026-3593 (heap use-after-free, DoH path)
- Node.js CVE-2025-55130 (file permissions bypass)

Rebuilding on a current alpine base with Node 22 removes all of them
(verified in a rebuild — clean Trivy result). Zigbee2MQTT 2.7 → 2.14
also carries adapter stability and security fixes for the EZSP/Ember
path used by the SONOFF dongles on the iHost.

Note: this PR changes the version in config.json; the matching image
`ghcr.io/ihost-open-source-project/hassio-ihost-zigbee2mqtt-{arch}` at
version 2.14.4-1 needs to be built and pushed for the store update to
take effect. A working open Dockerfile for an armv7 build (alpine 3.22
+ bashio, mirroring the upstream recipe) is available in my fork —
happy to send it as a follow-up PR if that helps.

---------------------------------------------------------------------

## PR 3: hardening/dongle-flasher-privileges

Titel: feat: drop full_access from SONOFF Dongle Flasher, keep explicit capabilities

Body:

The Dongle Flasher currently requests `full_access: true` plus
`apparmor: false`, which grants the container unrestricted access to
the host (all devices, the host filesystem path map, and no MAC
enforcement).

Looking at what the app actually needs:

- Serial/USB access to the dongles → covered by `uart: true` +
  `udev: true`
- GPIO 58/59 sysfs access for flashing the internal iHost MG21 →
  covered by `gpio: true` + `kernel_modules: true` + the existing
  `SYS_ADMIN`, `SYS_MODULE`, `SYS_RAWIO`, `SYS_RESOURCE` capabilities
  (the bundled `gpioReset.sh` / `gpioBootloader.sh` only remount sysfs
  and toggle GPIO 58/59)
- No other host paths are accessed

This PR removes `full_access` and `apparmor: false` while keeping every
explicit permission, so the container keeps all flashing functionality
but no longer gets blanket host access. CHANGELOG entry added.

If flashing a specific dongle model turns out to require an additional
device node, that can be added explicitly via `devices` instead of
re-enabling `full_access`.
