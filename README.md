# iHost Apps — hardened fork

Hardened fork of [iHost-Open-Source-Project/hassio-ihost-addon](https://github.com/iHost-Open-Source-Project/hassio-ihost-addon)
for Home Assistant on the SONOFF iHost.

> **Terminology:** Home Assistant renamed *add-ons* to *apps* in
> release 2026.2. This README uses the new term; the repository
> structure, config keys and Supervisor API still use the old
> `addon`/`addons` names, per the official
> [glossary](https://contributors.home-assistant.io/glossary/app).

## Why this fork exists

A security audit of the upstream repository (configs + published
images) found:

- Zigbee2MQTT pinned at 2.6.3 (8 months of upstream security fixes
  missing) on an image with 152 HIGH/CRITICAL findings
- Several closed-source app images built on stale bases (one
  still containing Debian 11 bullseye OpenSSL with CVE-2022-2274)
- No documented network endpoints per app
- Excessive privileges (full_access, AppArmor disabled) where
  explicit capabilities would do

This fork:

1. **Rebuilds what is rebuildable.** The Zigbee2MQTT app now has an
   open Dockerfile (alpine 3.22, Node 22, Zigbee2MQTT 2.14.4) built in
   CI with SBOM, provenance and a Trivy gate (HIGH/CRITICAL fail the
   build).
2. **Monitors what is closed.** The prebuilt iHost images this fork
   still consumes are scanned weekly; findings open a tracking issue.
3. **Gives back.** Generic improvements are proposed upstream as PRs;
   the fork stays minimal to keep upstream merges clean.

## App status

| App | Image | Notes |
|---|---|---|
| Zigbee2MQTT | own build (this repo) | 2.14.4-2, hardened base, CI gate |
| Matter Bridge, eWeLink, Dongle Flasher, Hardware Control | upstream images, pinned | weekly scan + tracking issues |

## Weekly schedule (Mon)

- `scan.yml` 04:00 — Trivy scan of all images, auto-issue on findings
- `upstream-sync.yml` 04:30 — merge upstream master into a sync branch

## Install in Home Assistant

Settings → Apps → ⋮ → App repositories →
`https://github.com/otih/hassio-ihost-addon`

Or click:

[![Add App Repository](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fotih%2Fhassio-ihost-addon)

## License

MIT — like upstream. See [LICENSE](./LICENSE).
