# Changelog

All notable changes to this integration are documented here. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this
project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Local setup without an account or API token, plus "New LazyPot found"
  network discovery. Requires compatible firmware with the LazyPot integration
  channel enabled; updating the integration alone does not enable local reports.
- Local-only pots get soil moisture, water tank, water tank empty, last watered,
  last dose, care state, battery, next check-in and last report entities, plus
  battery voltage and Wi-Fi signal sensors disabled by default. Last reports
  persist across restarts; local-only entities become unavailable after 36 hours
  without a report.
- Connection-channel switches for LazyPot app, LazyPot integration and MQTT.
  Requests travel in the reply to the next local report and change channel use
  from the next wake. `pending` remains true until a later report confirms the
  request. Firmware refuses to disable every channel, enable the app without a
  previous account link, or enable MQTT without a configured broker. Refused
  requests can remain pending; disabling the integration channel also stops its
  future reports. These are not watering controls.
- When cloud and local entries know the same pot, the cloud device keeps its
  entity set and takes newer local readings, with channel switches added. This
  needs the smart-home API's matching `deviceId`; it does not add the extra
  local-only sensors or guarantee cloud-independent cloud-entry availability.

### Documentation

- Separated released cloud setup from local setup on `master`, with entity,
  trusted-LAN transport and next-wake limitations. As checked on 2026-12-01,
  v1.0.3 remains the latest published integration release. The source version
  1.1.0 is not a published release. The public Commercial firmware download
  returned 1.0.46; compatible local firmware availability for every pot has not
  been verified.

## [1.0.3] - 2026-11-02

### Changed

- LazyPot is now in the HACS default store. The README installation steps
  start with searching for LazyPot in HACS instead of adding a custom
  repository.
- New README with installation buttons, entity overview, example automation,
  privacy notes and the public roadmap.
- Added a roadmap, contributing guide, security policy and issue templates.

## [1.0.2] - 2026-10-25

### Changed

- Config entries are now identified by your LazyPot account instead of part
  of the token. Existing installs migrate automatically on the next start.
- Re-authentication refuses a token from a different LazyPot account.
- Adding the same LazyPot account twice is blocked.

### Fixed

- API requests now time out after 30 seconds instead of hanging.
- A timeout or invalid response no longer prevents the integration from
  loading.

## [1.0.1] - 2026-10-25

### Added

- Re-authentication flow. When the token is revoked or rejected, Home
  Assistant asks for a new token. The existing entry, devices and entities
  are kept.

### Changed

- Removed the empty options flow placeholder.
- Minimum Home Assistant version is now 2024.11.0.

## [1.0.0] - 2026-10-15

First release, verified end to end in a real Home Assistant instance against
a real LazyPot account.

### Added

- Config flow with a scoped, read-only token. Your LazyPot password is never
  used.
- Sensors: moisture, battery, water level, last seen, last watered.
- Binary sensors: online, low battery, low water.
- hassfest and HACS validation on every push.

[Unreleased]: https://github.com/mikevollebregt/lazypot-homeassistant/compare/v1.0.3...HEAD
[1.0.3]: https://github.com/mikevollebregt/lazypot-homeassistant/releases/tag/v1.0.3
[1.0.2]: https://github.com/mikevollebregt/lazypot-homeassistant/releases/tag/v1.0.2
[1.0.1]: https://github.com/mikevollebregt/lazypot-homeassistant/releases/tag/v1.0.1
[1.0.0]: https://github.com/mikevollebregt/lazypot-homeassistant/releases/tag/v1.0.0
