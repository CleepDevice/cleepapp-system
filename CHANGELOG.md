# Changelog

## [Unreleased]

## [2.4.0] - 2026-03-26

### Changed

- Replace `postinst.sh` with declarative `scripts/postinst.json`
- Apply LED power/activity tweaks in `_on_start` (not on configure join barrier)
- Use config-tabs from Cleep design system
- Add black/isort pre-commit hooks (same setup as cleepapp-update)
- Drop unused DEFAULT_CONFIG keys (`ssl`, `auth`, `rpcport`) and strip them from runtime config
- Remove dead disk-monitoring stubs and orphan events/widgets (`status.update`, resource acquire/release, alert.disk, monitor.widget.js)

### Fixed

- Align config debug flag with `CleepConf.is_core_debugged`
- Start/stop monitoring tasks when enabling/disabling monitoring
- Detect Pi Zero LED polarity with `"zero" in model` (`.find("zero")` is falsy at index 0)
- Store monitorcpu/monitormemory UUIDs after creating missing devices (charts/events on first boot)
- Stop existing monitoring tasks before starting new ones (task leak)
- Keep app-debug option state in sync after RPC success
- Use `cl-btn-style` for reboot/poweroff buttons (design system)
- Crash-report toast uses the clicked value (not a raced config watch)
- Align backup delay validator with UI/docs (`5..60`)
- Return RPC promises for poweroff/restart so success toast is accurate
- Harden `get_logs` when filesystem read fails (`None` → `[]`)
- Restore clear-logs action in Troubleshoot tab
- Driver confirm copy: reboot only when the driver requires it

## [2.3.0] - 2024-09-30

### Fixed

- Fix documentation

### Changed

- Move monitoring widget to desc.json file
- Migrate drivers directive to config-drivers component
- Add new config-code component
- Update config to new Cleep components
- Improve monitoring (show/hide widgets, disable tasks)
- Use TaskFactory

## [2.2.0] - 2023-03-09

### Fixed

- Led state is not properly restored after a reboot

### Changed

- Restore original activity led trigger mode to default mode (mmc0) when enabled again
- Force option added to reboot and halt device functions

## [2.1.2] - 2022-01-25

### Fixed

- Move system python dependencies from core

### Added

- Codemirror CSS from core moved to system app

## [2.1.1] - 2021-07-27

### Fixed

* Fix LED tweak on raspi zero and oldest raspi (first version)

## [2.1.0] - 2021-05-18

* Implement power and activity leds tweaking

## [2.0.3] - 2021-05-11

* Backend: fix needrestart event issue

## [2.0.2] - 2021-05-04

* Backend: remove filesystem expansion feature. Performed with cleep-iso
* Backend: reboot after driver install/uninstall only if required
* Frontend: reload config after changes

## [2.0.1] - 2021-04-12

* Simplify function parameters checking
* Fix tests
* Improve code quality (lint)

## [2.0.0] - 2020-12-13

* Migrate to Python3
* Update after core changes
* Clean and optimize code
* Add unit tests
* Move Cleep and App updates to dedicated update app

## [1.1.0] - 2019-09-30

* Update after core update
* Improve layout
* Fix issues in front and back
* Add driver config tab

## [1.0.3] - 2019-02-25

* Improve install/uninstall/update module process stability

## [1.0.2] - 2018-10-20

* Check only released CleepOs version during update check
* Improve CleepOs update adding specific dialog with changes and new version available
* Disable by default auto application and CleepOs update
* Some other small improvements

## [1.0.1] - 2018-10-14

* Fix small issues

## [1.0.0] - 2018-10-08

* First official release
