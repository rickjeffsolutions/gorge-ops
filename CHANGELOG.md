# CHANGELOG

All notable changes to GorgeOps will be documented here.

---

## [2.4.1] - 2026-04-30

- Fixed a gnarly edge case in the leaderboard recalculation logic where contestants with identical elapsed times were getting ranked arbitrarily — referees were not happy (#1337)
- Dietary medical waiver PDF export no longer silently drops the physician co-sign field on waivers submitted after midnight UTC (honestly no idea how long this was broken)
- Performance improvements

---

## [2.4.0] - 2026-03-11

- Livestream timing overlay now supports sub-second hot dog count ticks; the old 1s polling interval was causing visible lag on broadcast feeds and a few streamers complained (#892)
- Sponsor contract management finally has bulk expiry alerts — you can set a warning threshold in days and it'll flag contracts in the dashboard sidebar instead of just quietly expiring
- Added preliminary support for Nathan-style world ranking adjustments when an official result gets protested; the protest queue was always there but it never actually fed back into the ranking engine (#441)
- Minor fixes

---

## [2.3.2] - 2025-12-04

- Patched the hot dog ingestion pipeline to handle malformed count payloads from certain third-party timing hardware — it was throwing a 500 and taking down the whole real-time feed which is a bad look during a live event (#788)
- Registration form now validates mustard yellow belt certification numbers against the expected format before submission instead of at referee review time

---

## [2.3.0] - 2025-09-17

- Big overhaul of the world ranking calculation module; the old implementation had some assumptions baked in about contest weight factors that were just wrong for regional qualifiers vs. sanctioned championship events
- Livestream overlay theming is now configurable per-event — sponsors kept asking for branded color schemes and I was tired of doing it manually in CSS every time (#203)
- Performance improvements
- Fixed a session timeout issue that was logging referees out mid-event, which was causing a whole situation