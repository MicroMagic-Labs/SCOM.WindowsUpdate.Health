# Changelog

## 2.1.0.4 — 2026-12-10 (private upgrade candidate)

- Corrected the MP description to list four monitors, rather than three.
- Corrected all monitor descriptions to reflect the existing enabled defaults.
- No changes to monitoring code, thresholds, intervals, dependencies, workflow identities, alert messages or override parameters. Retain the existing MicroMagic sealing key.
- Intended as an in-place upgrade from the sealed 2.1.0.3 candidate with existing unsealed override MPs retained. Sealing, import and override retention testing pending.

## 2026-12-10 — Pre-release identity reset

Renamed the MP to `WindowsUpdate.Health.Monitoring`; workflow IDs and source version retained. Fresh installation required; sealed build and SCOM validation pending.
