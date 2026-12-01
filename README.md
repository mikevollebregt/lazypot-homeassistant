<center>

<p align="center">
  <img src="https://raw.githubusercontent.com/mikevollebregt/lazypot-homeassistant/master/custom_components/lazypot/brand/logo@2x.png" alt="LazyPot" width="220">
</p>

<h1 align="center">LazyPot for Home Assistant</h1>

<p align="center">
  Bring your <a href="https://lazypot.nl">LazyPot</a> self-watering smart plant pots into Home Assistant:
  soil moisture, reservoir level, battery and watering history as native devices and entities.
</p>

<p align="center">
  <a href="https://github.com/mikevollebregt/lazypot-homeassistant/releases"><img alt="Release" src="https://img.shields.io/github/v/release/mikevollebregt/lazypot-homeassistant"></a>
  <a href="https://hacs.xyz"><img alt="HACS Default" src="https://img.shields.io/badge/HACS-Default-41BDF5.svg"></a>
  <a href="https://github.com/mikevollebregt/lazypot-homeassistant/actions/workflows/hassfest.yml"><img alt="hassfest" src="https://github.com/mikevollebregt/lazypot-homeassistant/actions/workflows/hassfest.yml/badge.svg"></a>
  <a href="https://github.com/mikevollebregt/lazypot-homeassistant/actions/workflows/hacs.yml"><img alt="HACS validation" src="https://github.com/mikevollebregt/lazypot-homeassistant/actions/workflows/hacs.yml/badge.svg"></a>
  <img alt="Home Assistant 2024.11+" src="https://img.shields.io/badge/Home%20Assistant-2024.11%2B-18BCF2">
  <a href="https://github.com/mikevollebregt/lazypot-homeassistant/blob/master/LICENSE"><img alt="License: MIT" src="https://img.shields.io/github/license/mikevollebregt/lazypot-homeassistant"></a>
</p>

</center>

---

LazyPot is a complete smart plant pot: it measures the soil, waters the plant
from its own built-in reservoir and tells you when the reservoir needs a
refill. No loose sensors, tubing or DIY pump build. This integration makes
your LazyPots show up in Home Assistant, so you can put your plants on your
dashboards and use their readings in automations. Choose the released cloud
integration or the local-network setup described below, depending on your
integration version and pot firmware.

- Website: [lazypot.nl](https://lazypot.nl)
- Smart home overview: [lazypot.nl/smart-home](https://lazypot.nl/smart-home)
- Public roadmap and voting: [lazypot.nl/roadmap](https://lazypot.nl/roadmap)

## Status

Release status checked on **2026-12-01**.

| Connection | Availability | What it does |
| --- | --- | --- |
| **Cloud account** | Released in [v1.0.3](https://github.com/mikevollebregt/lazypot-homeassistant/releases/tag/v1.0.3), the latest published release | Read-only account devices and entities, polled every 10 minutes |
| **Local network** | Implemented on `master`, not yet in a published integration release | Pots push readings directly to Home Assistant; channel switches are applied at the next check-in |

- **Install via HACS:** Listed in the default store since 2026-11-02 ([hacs/default#11984](https://github.com/hacs/default/pull/11984)).
- **Local firmware requirement:** Your pot must support the **LazyPot integration** channel. The public Commercial firmware download returned **1.0.46** on the check date; local support is present in the newer firmware source, but availability for every pot has not been verified. Do not assume a normal firmware update enables it. [Ask about compatible firmware](https://github.com/mikevollebregt/lazypot-homeassistant/discussions).
- **Watering controls:** Water now, dose controls and pause/resume are not provided by this custom integration. Local channel switches are connection settings, not watering controls.

See the [changelog](https://github.com/mikevollebregt/lazypot-homeassistant/blob/master/CHANGELOG.md) for released and unreleased changes and the
[roadmap](https://github.com/mikevollebregt/lazypot-homeassistant/blob/master/ROADMAP.md) for what comes next.

## What you get

### Cloud account, released

Each pot on your account becomes a Home Assistant device with these entities:

| Entity | Type | Description |
| --- | --- | --- |
| Moisture | Sensor (%) | Soil moisture measured by the pot |
| Water level | Sensor (%) | How full the built-in reservoir is |
| Battery | Sensor (%) | Battery level |
| Last watered | Sensor (timestamp) | When the pot last watered the plant |
| Last seen | Sensor (timestamp) | When the pot last reported in |
| Online | Binary sensor (connectivity) | The API's online flag, based on a report within 24 hours, not an always-awake connection |
| Low battery | Binary sensor (battery) | On when the battery is below 20% |
| Low water | Binary sensor (problem) | On when the reservoir is below 15% |

### Local network, unreleased integration code

For a local-only pot, the current `master` code provides:

| Entity | Type | Description |
| --- | --- | --- |
| Soil moisture, Water tank, Battery | Sensors (%) | Values reported by the pot |
| Water tank empty | Binary sensor (problem) | The pot's own low-water flag, not the cloud's 15% threshold |
| Last watered | Sensor (timestamp) | Last known watering time |
| Last dose | Sensor (mL) | Last dose reported by the pot |
| Care state | Sensor | Care state reported by the pot |
| Next check-in | Sensor (timestamp) | Expected next check-in when the pot has a known clock |
| Last report | Sensor (timestamp) | When Home Assistant received the report |
| Battery voltage, Wi-Fi signal | Diagnostic sensors (V, dBm) | Disabled by default |
| LazyPot app, LazyPot integration, MQTT | Configuration switches | Request connection-channel changes at the next check-in |

Local-only entities retain their last reported values over a Home Assistant
restart and become unavailable after 36 hours without a report. A field the
pot does not supply can remain unknown. There are no separate local-only
Online or Low battery entities.

If you configure both cloud and local entries, matching pots keep the cloud
device and its entity set, with newer local readings overlaid and channel
switches added. This requires the smart-home API to return the matching
`deviceId`. The extra local-only sensors are not added to that cloud device.
This is not a promise of cloud-independent availability for the cloud entry.

## Installation

### HACS (recommended)

[![Open your Home Assistant instance and open this repository inside HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=mikevollebregt&repository=lazypot-homeassistant&category=integration)

Or manually in HACS:

1. Open HACS in Home Assistant and search for **LazyPot**.
2. Open it and click **Download**.
3. Restart Home Assistant.

You no longer need to add it as a custom repository. If you did that before
the store listing, it keeps working and you can leave it as is.

### Manual

1. Download the [latest release](https://github.com/mikevollebregt/lazypot-homeassistant/releases/latest).
2. Copy `custom_components/lazypot` into the `custom_components` folder of your Home Assistant configuration directory.
3. Restart Home Assistant.

### Local code before the next release

The normal HACS download and the latest-release link above install the
released cloud version. They do **not** yet include local setup.

If you already have compatible firmware and want the unreleased integration,
download the [current `master` source](https://github.com/mikevollebregt/lazypot-homeassistant/archive/refs/heads/master.zip),
copy its `custom_components/lazypot` directory into your Home Assistant
configuration's `custom_components` directory, and restart Home Assistant.
Back up your configuration first. This is unreleased code, not a tagged
release. Otherwise, use cloud setup or wait for the next integration release.

## Configuration

Requires **Home Assistant 2024.11 or newer**.

[![Open your Home Assistant instance and start setting up LazyPot.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=lazypot)

### Cloud account

1. Sign in on [lazypot.nl](https://lazypot.nl) and open your account's
   [API tokens](https://lazypot.nl/account/integrations) page.
2. Create a token and copy it. It is shown only once.
3. In Home Assistant go to **Settings, Devices & services, Add integration**
   and search for **LazyPot**.
4. On versions with the connection menu, select **Through my LazyPot account (cloud)**.
   In v1.0.3 the token form opens directly.
5. Paste the token. All pots on your account are added as devices.

Cloud setup requires a LazyPot account with linked pots and internet access
to the smart-home API. If you revoke the token later, Home Assistant asks you
to re-authenticate. Use a replacement token from the same account to keep your
existing devices, entities and history.

### Local network

Requires the unreleased integration code above and compatible pot firmware.
No LazyPot account or API token is needed for the local integration.

1. During the pot's Wi-Fi setup, enable the **LazyPot integration** channel.
   If that option is missing, confirm firmware and setup-app compatibility
   before continuing. Adding the integration in Home Assistant does not enable
   the channel on an older pot.
2. Put the pot and Home Assistant on a trusted LAN where mDNS discovery and
   direct HTTP access to Home Assistant are allowed. The firmware discovers
   Home Assistant via mDNS, with `homeassistant.local:8123` as a fallback.
   HTTPS-only access or an isolated guest network is not sufficient for this
   current local transport.
3. Add **LazyPot**, choose **On my home network (no account)** and confirm.
   Alternatively, confirm **New LazyPot found** when discovery appears while
   a compatible pot is awake.
4. Leave Home Assistant running and wait for the pot's next report. One local
   entry receives all reporting pots on the network; each appears after its
   first report. Discovery alone does not supply readings or wake a pot.

**Sleep and channel-switch limits:** Pots sleep between check-ins. Home
Assistant cannot wake or poll them for fresh local readings. A channel switch
shows the requested state immediately with `pending: true`; the request is
sent in the response to the next local report, and channel use changes from
the next wake. `pending` clears only when a later report confirms the requested
state, not when you click the switch.

The firmware refuses to turn off every channel, to enable the app without a
previous account link, or to enable MQTT without a previously configured
broker. A refused request can remain pending. Turning off **LazyPot
integration** stops future direct reports, so do not rely on that disabled
channel to turn itself back on or confirm its final state. Keep another
configured channel available, or use the pot's setup to recover access.

The **MQTT** switch does not configure a broker or install Home Assistant's
MQTT integration. Direct local reporting here does not require MQTT. Do not
assume that features of a separate firmware MQTT path are entities or services
of this custom integration.

## Example automation

Get a phone notification when a reservoir needs refilling. This example uses
the cloud Low water entity. For a local-only pot, use its Water tank empty
entity instead. Replace the entity and notify service with your own.

```yaml
automation:
  - alias: "LazyPot reservoir almost empty"
    triggers:
      - trigger: state
        entity_id: binary_sensor.living_room_pot_low_water
        to: "on"
    actions:
      - action: notify.mobile_app_your_phone
        data:
          title: "Refill your LazyPot"
          message: "The reservoir of {{ trigger.to_state.attributes.friendly_name }} is almost empty."
```

A ready-made dashboard card and importable automation blueprints are
[planned](https://lazypot.nl/roadmap/home-assistant-dashboard-card-and-blueprints).
Share your own dashboards and automations in
[Show and tell](https://github.com/mikevollebregt/lazypot-homeassistant/discussions/categories/show-and-tell).

## How it works, data and privacy

- **Cloud:** The integration reads your account's pots from the LazyPot
  smart-home API (`smarthome.lazypot.nl`) every 10 minutes. It uses a separate,
  revocable read-only token, never your LazyPot password. The API returns only
  pots belonging to that account.
- **Local:** With compatible firmware and the unreleased integration, pots
  send readings directly to a local-only Home Assistant webhook over HTTP.
  This path needs no cloud account or API token. It is a trusted-LAN transport,
  not encrypted or authenticated per pot. Do not expose the webhook to the
  internet or untrusted clients. Enabling local reporting does not disable
  cloud or MQTT reporting if those channels are also enabled.
- **Battery-powered check-ins:** Cloud pots have historically reported roughly
  every 12 hours; actual timing depends on firmware and care scheduling. Local
  push means a report at check-in, not continuous measurements. Faster cloud
  polling and pressing a channel switch do not wake a sleeping pot.

Developers who want to build their own cloud integration can use the API:
[smarthome.lazypot.nl/swagger](https://smarthome.lazypot.nl/swagger/index.html).

## Roadmap

The roadmap is public and you can vote and comment on every item on
[lazypot.nl/roadmap](https://lazypot.nl/roadmap). Home Assistant items:

| Item | Status |
| --- | --- |
| [Home Assistant integration](https://lazypot.nl/roadmap/home-assistant-integration) | Shipped |
| [More developer API endpoints](https://lazypot.nl/roadmap/more-developer-api-endpoints) | Shipped |
| [Official HACS store listing](https://lazypot.nl/roadmap/hacs-default-store-listing) | Shipped |
| [Dashboard card and automation blueprints](https://lazypot.nl/roadmap/home-assistant-dashboard-card-and-blueprints) | Planned |
| [Control watering from Home Assistant](https://lazypot.nl/roadmap/home-assistant-watering-controls) | Planned |
| [Local control (no cloud needed)](https://lazypot.nl/roadmap/local-control) | Local reporting and channel switches implemented; integration release pending, compatible firmware required |
| [Real-time WebSocket API](https://lazypot.nl/roadmap/real-time-websocket-api) | Planned for the cloud API, separate from local push |

More detail in [ROADMAP.md](https://github.com/mikevollebregt/lazypot-homeassistant/blob/master/ROADMAP.md).

## Support and feedback

- Found a bug? [Open an issue](https://github.com/mikevollebregt/lazypot-homeassistant/issues/new/choose).
- Question or idea? Start a [discussion](https://github.com/mikevollebregt/lazypot-homeassistant/discussions).
- Want a feature? Vote or comment on the [roadmap](https://lazypot.nl/roadmap), or suggest a new item there.

To share logs, enable debug logging first:

```yaml
logger:
  logs:
    custom_components.lazypot: debug
```

Never post your API token, MQTT credentials or Wi-Fi password in an issue or discussion.

## About

Hi, I'm Mike. I design and build LazyPot myself in the Netherlands: the pot,
the electronics, the firmware, the app and the servers behind it. I wanted my
plants to be part of my smart home without a pile of separate sensors, tubes
and YAML, and this integration is how LazyPot becomes a proper Home Assistant
device.

If something does not work, the person who built it is the one reading your
issue. More about me and how LazyPot was made:
[lazypot.nl/meet-the-maker](https://lazypot.nl/meet-the-maker).

## Development

Contributions are welcome, see [CONTRIBUTING.md](https://github.com/mikevollebregt/lazypot-homeassistant/blob/master/CONTRIBUTING.md).

```bash
# Link the integration into a local or throwaway Home Assistant config directory
ln -s "$(pwd)/custom_components/lazypot" <ha_config_dir>/custom_components/lazypot
```

Every push runs [hassfest](https://github.com/mikevollebregt/lazypot-homeassistant/blob/master/.github/workflows/hassfest.yml) and the
[HACS action](https://github.com/mikevollebregt/lazypot-homeassistant/blob/master/.github/workflows/hacs.yml).

## License

[MIT](https://github.com/mikevollebregt/lazypot-homeassistant/blob/master/LICENSE)
