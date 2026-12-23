# Changelog

> **In short:** material design and contract changes, newest first. Nothing has been implemented or released.

## 2026-12-23

- Guest access follows ADR-0023: Attendance supplies and withdraws eligibility through the `guestAccess` port and checks it on every guest operation. The `guestSource` surface is removed, which closes the dependency cycle with Authentication.
- Published the target public contract `1.0.0-target` for Attendance.
- Added capability, infrastructure requirement and toolchain declarations.
- Adopted shared contribution and agent instructions and repository configuration.
