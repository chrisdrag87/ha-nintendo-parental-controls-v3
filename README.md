# Nintendo Switch parental controls (v3 patch)

Temporary custom copy of Home Assistant's built-in `nintendo_parental_controls` integration, for use while the
built-in one fails with `HTTP 400 (update_required)` after Nintendo moved three read endpoints from `/v2/` to `/v3/`
(home-assistant/core#198182).

- Same domain as the built-in integration, so this copy overrides it.
- Bundles `pynintendoparental` from pantherale0/pynintendoparental PR #166 (commit 8d64cce), MIT-licensed
  (see `LICENSE-pynintendoparental`). Needs `pynintendoauth==1.0.3`, which HA installs automatically.
- `entity.py` reads `firmwareVersion` and `serialNumber` with `.get()`, since the v3 device object drops some fields.
- Only the read calls have been tested. Write calls (limits, bedtime, restriction mode) are untested.

**Remove this repo from HACS and restart HA once the built-in integration is fixed**, otherwise this copy keeps overriding it.

## Licenses
- Integration code derived from Home Assistant Core (Apache License 2.0), see `LICENSE-homeassistant.md`.
- Bundled library `pynintendoparental` (MIT), see `LICENSE-pynintendoparental`.
