# Privacy & Network Endpoints

This document lists the network endpoints each add-on in this repository
communicates with, so users can make informed decisions and configure
firewall rules (allow-lists / DNS block-lists) before installing.

It was compiled by static inspection of the add-on configurations, the
build recipes in this repository, and the published container images.

## Summary

| Add-on | Cloud access by design | Internet access at runtime |
|---|---|---|
| eWeLink Smart Home | **Yes** (eWeLink cloud) | Yes |
| eWeLink Remote Gateway | No | No (local only) |
| iHost Hardware Control | No | No (local only) |
| Matter Bridge for iHost | No | No (local only) |
| SONOFF Dongle Flasher | No | Yes (firmware metadata from GitHub) |
| Zigbee2MQTT | No | Optional (CDN stylesheet in onboarding UI) |

All other add-ons in this repository (ESPHome, Matter Server, Node-RED,
OpenThread Border Router, Silicon Labs Multiprotocol, SSH) are builds of
well-known upstream projects; see their respective documentation for
endpoints.

## eWeLink Smart Home

This add-on is a cloud bridge. It cannot work without Internet access.

Outbound connections (region-dependent):

- API servers: `eu-apia.coolkit.cc`, `us-apia.coolkit.cc`,
  `as-apia.coolkit.cc`, `ir-apia.coolkit.cc`, `cn-apia.coolkit.cn`
  (selected via the account's region; test environment:
  `test-apia.coolkit.cn`, `test-dispa.coolkit.cn`)
- WebSocket dispatcher for realtime device state (host returned by the
  API)
- CMS content service (`<region>-apia.coolkit.cc` /
  `.cn`/appcms-service), queried with model name, firmware version,
  region and locale
- Connectivity checks against `1.1.1.1`, `www.cloudflare.com`,
  `www.apple.com`, `connectivitycheck.gstatic.com`

Credentials: the add-on stores your eWeLink account access/refresh
tokens in its data directory.

## SONOFF Dongle Flasher

- Firmware list and firmware images are downloaded from
  `raw.githubusercontent.com/iHost-Open-Source-Project/hassio-ihost-sonoff-dongle-flasher`
  (see `FIRMWARE_BASE_URL` in the source)

## Zigbee2MQTT

- Zigbee2MQTT itself runs fully local (MQTT + Zigbee).
- The onboarding web UI loads a CSS stylesheet from
  `cdn.jsdelivr.net` when opened. If the onboarding UI is not used,
  there is no Internet access.

## eWeLink Remote Gateway / iHost Hardware Control / Matter Bridge

No outbound Internet endpoints found. These add-ons communicate with:
the Supervisor API, the MQTT broker, and local Bluetooth/Z-Wave/Zigbee
hardware.

## Recommendations

If you run Home Assistant in a restricted network:

1. Allow DNS and (for eWeLink Smart Home) the coolkit.cc/.cn endpoints
   above.
2. Add-on images are pulled from `ghcr.io` and
   `pkg-containers.githubusercontent.com`.
3. Consider a default-deny egress rule for the Home Assistant host and
   monitor the log — any add-on update that introduces new endpoints
   will then surface in the firewall log instead of silently phoning
   home.
