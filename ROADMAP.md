# Roadmap

The source of truth for the LazyPot roadmap is
[lazypot.nl/roadmap](https://lazypot.nl/roadmap). Every item there can be voted
on and commented on, and you can suggest new items. Votes and comments directly
influence what gets built next. This file summarises the Home Assistant side.

Last checked: 2026-12-06.

## Shipped

- **Home Assistant integration** (v1.0.0, 2026-10-15).
  Every pot as a device with moisture, water level, battery, last watered,
  last seen, online, low battery and low water entities. Verified end to end
  in a real Home Assistant instance against a real account.
  [Roadmap item](https://lazypot.nl/roadmap/home-assistant-integration)
- **Re-authentication flow** (v1.0.1 and v1.0.2, 2026-10-25).
  A revoked token can be replaced from the Home Assistant UI, the entry is
  tied to your LazyPot account instead of the token, and duplicate accounts
  are blocked. Requested during the HACS review.
- **Official HACS store listing** (2026-11-02).
  Merged into the HACS default store via
  [hacs/default#11984](https://github.com/hacs/default/pull/11984). Search for
  LazyPot in HACS, no custom repository needed.
  [Roadmap item](https://lazypot.nl/roadmap/hacs-default-store-listing)
- **Local reporting and connection-channel switches** (v1.1.0, 2026-12-06).
  Account-free local setup, network discovery, direct readings over your home
  network and switches for the app, integration and MQTT channels. Needs pot
  firmware 1.0.49 or newer (public since 2026-12-06) with the LazyPot
  integration channel enabled on the pot.
  [Roadmap item](https://lazypot.nl/roadmap/local-control)
- **Developer API** for your own integrations: device list, device detail,
  reading history and online status.
  [API docs](https://smarthome.lazypot.nl/swagger/index.html),
  [roadmap item](https://lazypot.nl/roadmap/more-developer-api-endpoints)

## Planned

- **Dashboard card and automation blueprints.** A ready-made dashboard card
  and one-click blueprints for: reservoir almost empty, battery low, pot
  offline, plant too dry and an away-mode summary.
  [Roadmap item](https://lazypot.nl/roadmap/home-assistant-dashboard-card-and-blueprints)
- **Control watering from Home Assistant.** Planned water-now, bounded-dose
  and pause/resume controls. These are not implemented by this custom
  integration, including its local channel switches. Sleeping pots impose
  next-check-in constraints; no immediate execution is promised.
  [Roadmap item](https://lazypot.nl/roadmap/home-assistant-watering-controls)
- **Real-time cloud WebSocket API.** Cloud push updates instead of polling,
  separate from the implemented local report webhook.
  [Roadmap item](https://lazypot.nl/roadmap/real-time-websocket-api)

## Local mode notes

- **Limits:** Local push happens when the pot wakes, not continuously.
  Channel requests travel in the next report response and affect subsequent
  wakes; confirmation needs a later report. These switches do not water a
  plant, set a dose or pause care. MQTT requires a separately configured broker.
- **Cloud plus local:** Matching by the API's `deviceId` keeps the cloud device
  and its entity set, with newer local readings and channel switches. It does
  not add all local-only sensors or guarantee cloud-independent operation of
  the cloud entry.

## Compatibility

- Pots on firmware older than 1.0.49 do not gain local reporting just by
  updating this integration. They install 1.0.49 over the air at their next
  check-in; then enable the LazyPot integration channel in the app.
- Local reporting uses mDNS and direct HTTP on a trusted LAN. It is not a
  remote-access service and does not need an MQTT broker.
