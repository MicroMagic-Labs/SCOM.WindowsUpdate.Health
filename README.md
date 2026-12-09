<p align="center"><img src="assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | Windows Update Health Monitoring

> **Smarter monitoring. Less noise. More control.**

Independent community management pack for System Center Operations Manager (SCOM).

**Status:** pre-release development · **Source version:** 2.1.0.3

## Why this management pack exists

Counting missing updates alone does not show how long they have been outstanding. Age-based monitoring allows administrators to align alerts to patching schedules while separating reboot, scan and installation health.

## Design and features

Uses Windows Update Agent metadata, including LastDeploymentChangeTime as the age source (publication/revision metadata exposed by the configured update service, not the date a patch first became applicable). Online search can fall back to cached offline metadata; by default an online failure alone does not alert if the fallback is usable. Offline results may be stale and do not prove that the update service is reachable or that patching is complete. Reboot age uses tracked first-seen state and optional ConfigMgr and file/rename signals. Scan-age handling is ConfigMgr-aware. Four diagnostic tasks are included.

## Default monitoring configuration

| Workflow type | Total | Enabled in source |
| --- | --- | --- |
| Rules | 0 | 0 |
| Unit monitors | 4 | 4 |
| Discoveries | 0 | 0 |


## Installation and configuration

Target is Windows Server Operating System. Review the four enabled monitors before importing into a broad scope. Default age warning/critical thresholds are 60/90 days for outstanding updates, scan age and installation age; reboot age uses 30/60 days. Set class-specific thresholds and exclusions via overrides. Definition, driver, preview and MSRT updates are excluded from outstanding update checks by default. Use diagnostic tasks to investigate alert context. Do not assume a successful cached search means online scan health.

Read the [administration guide](docs/Administration-Guide.md) for dependencies, individual workflow IDs, defaults, override parameters, tasks, views and limitations.

## Source and releases

- [Management pack XML](src/Custom.WindowsUpdate.Health.Monitoring.xml) — development source, not a sealed release.
- [Release checklist](docs/RELEASE-CHECKLIST.md) — validation requirements.
- [Releases](https://github.com/MicroMagic-Labs/SCOM.WindowsUpdate.Health/releases) — no published sealed release yet.

The intended distribution model is a sealed MP with separate unsealed override MPs. Compatibility and upgrade validation are pending. Do not interpret this source version as a supported production release.

## Limitations

This is not a patch deployment or compliance certification tool. WUA metadata, history, scan policy, permissions and ConfigMgr integration affect results. Unknown dates and scan failures require interpretation; validate against the configured update source.

## Feedback

When reporting an issue, include the MP version, SCOM version/update rollup, target OS, effective workflow configuration, expected behaviour and actual behaviour. Remove identifying information and secrets from diagnostics before sharing.

## Licence

Distribution and licensing pending review.

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.
