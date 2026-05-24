# AC LAN — Home Assistant integration

Local-only (no cloud) control of Midea-protocol air conditioners and appliances
over the LAN, on port `6444`. Domain: **`ac_lan`**.

This is our own maintained build, used at home for the office AC
(Neoclima Therminator 3.2, a rebranded GD Midea unit with an SK-series WiFi
stick). Kept as a separate repo so we can patch it independently and pin a
version that actually loads on the current Home Assistant.

## Why this exists

The original [`georgezhao2010/midea_ac_lan`](https://github.com/georgezhao2010/midea_ac_lan)
is archived and its last release (v0.3.22) no longer imports on modern Home
Assistant (`cannot import name 'TIME_DAYS' from 'homeassistant.const'`). The
active community fork [`wuwentao/midea_ac_lan`](https://github.com/wuwentao/midea_ac_lan)
keeps pace with HA. This repo is a rebrand of that fork (v0.6.11) under the
`ac_lan` domain.

## Install

**HACS (custom repository):** add `tggo/ha-ac-lan` as an Integration, install,
restart HA.

**Manual:** copy `custom_components/ac_lan/` into your HA `config/custom_components/`
and restart.

The protocol engine is the [`midea-local`](https://pypi.org/project/midea-local/)
PyPI package (pinned in `manifest.json`); HA installs it automatically.

## Adding a device

`Settings → Devices & Services → Add Integration → AC LAN`.

- **Discover automatically** works only when HA is on the same broadcast domain
  as the appliance. If the AC is across a router/VPN (e.g. reachable over
  WireGuard but on another subnet), use **Configure manually** and enter the IP,
  `device_id`, `token` and `key`.
- For V3 devices the `token`/`key` are fetched once from the Midea cloud
  (NetHome Plus / MSmartHome account). After that, all control is local. You can
  obtain them out-of-band with
  [`msmart-ng discover`](https://github.com/mill1000/midea-msmart) and paste them
  into the manual flow.

## Credits / License

MIT. Original work © George Zhao and the `wuwentao/midea_ac_lan` contributors.
This is a rebranded redistribution under the same MIT license — see `LICENSE`.
