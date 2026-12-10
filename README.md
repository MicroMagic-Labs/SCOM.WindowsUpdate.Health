<p align="center"><img src="assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | Windows Update Health Monitoring

> **Smarter monitoring. Less noise. More control.**

Independent community management pack for System Center Operations Manager (SCOM).

**Status:** pre-release development · **Source version:** 2.1.0.4

## Why this management pack exists

Knowing that a server is missing ten updates is useful, but knowing that one of those updates has been outstanding for months is often much more useful. And a server with no outstanding updates isn't necessarily healthy if it hasn't scanned or installed anything recently.

This pack brings those different questions together in SCOM, so you can focus on the age and health of updates rather than chasing a number.

## Design and features

- **Outstanding updates:** Measures age using the publication/revision date (`LastDeploymentChangeTime`) exposed by the Windows Update Agent and configured update source. This is not necessarily the date the update first became applicable to a server.
- **Pending reboots:** Tracks how long a reboot has been pending, with optional ConfigMgr, computer rename and pending file rename checks.
- **Scan and installation health:** Monitors the age of scans and successful installations separately, with ConfigMgr-aware scan handling.
- **Diagnostics:** Four tasks help you investigate what is happening without having to start from scratch.

An online update search can fall back to locally cached metadata. By default, an online search failure alone won't raise an alert if the offline fallback is usable. That helps avoid unnecessary noise, but cached data may be out of date and does not prove the update service is reachable.

## Default monitoring configuration

| Workflow type | Total | Enabled in source |
| --- | --- | --- |
| Rules | 0 | 0 |
| Unit monitors | 4 | 4 |
| Discoveries | 0 | 0 |


## Getting started

The pack targets the **Windows Server Operating System** class in SCOM, and all four monitors are enabled out of the box. Before rolling it out widely, take a moment to review the defaults and make sure they fit your patching schedule.

| What we're monitoring | Warning | Critical |
| --- | ---: | ---: |
| Outstanding update age | 60 days | 90 days |
| Last successful scan age | 60 days | 90 days |
| Last successful installation age | 60 days | 90 days |
| Pending reboot age | 30 days | 60 days |

These are starting points, not a patching policy. You can adjust thresholds, including those for individual update classifications, and exclusions through overrides. Definition updates, drivers, previews and MSRT updates are excluded from the outstanding update check by default, so the focus stays on the updates you're more likely to care about.

If an alert does appear, give the built-in diagnostic tasks a try; they're there to help you get to the bottom of it. One thing to remember: a successful offline scan doesn't necessarily mean your online scan is healthy.

The [administration guide](docs/Administration-Guide.md) has the full list of dependencies, workflows, defaults, overrides, tasks and views, along with the finer technical details.

## Source and releases

Version 2.1.0.4 corrects descriptions only; all four monitors were already enabled. Monitoring logic, defaults and override parameters are unchanged. In-place upgrade from the sealed 2.1.0.3 candidate is pending validation. See [changelog](CHANGELOG.md).

- [Management pack XML](src/WindowsUpdate.Health.Monitoring.xml) — development source, not a sealed release.
- [Release checklist](docs/RELEASE-CHECKLIST.md) — validation requirements.
- [Releases](https://github.com/MicroMagic-Labs/SCOM.WindowsUpdate.Health/releases) — no published sealed release yet.

The plan is to distribute sealed management packs, with your own settings kept in separate unsealed override MPs. For now, this is development source: compatibility and upgrade checks are still outstanding, and there is no supported production release.

## Limitations

This pack helps you understand update health; it doesn't install updates or certify compliance. Results depend on the Windows Update Agent, its metadata and history, scan policy, permissions and any ConfigMgr integration. If the data is missing or a scan fails, investigate the configured update source before drawing conclusions.

## Feedback

Found a bug, spotted something that could be better, or have an idea for a useful addition? We'd love to hear from you. Open a GitHub issue with the MP version, SCOM version and update rollup, target OS, effective workflow configuration, and what you expected versus what actually happened. Please sanitise diagnostics before sharing them and leave out identifying information and secrets.

## Support MicroMagic

If you've found any of the MicroMagic management packs useful and would like to support their continued development, you're more than welcome to [buy me a coffee (or a beer)](https://buymeacoffee.com/micromagic).

## Disclaimer

**No warranties.** This software and accompanying documentation are provided "as is" and "as available", without warranty, representation or condition of any kind, whether express, implied or statutory. To the fullest extent permitted by applicable law, all implied warranties and conditions, including merchantability, satisfactory quality, fitness for a particular purpose, non-infringement and accuracy, are excluded.

**Test before production.** Thoroughly test the software in a controlled lab, sandbox or staging environment before using it on live systems, real data or production workloads. Review the monitoring configuration, maintain appropriate backups and validate compatibility with your environment.

**Use at your own risk.** You assume responsibility for installing, running and relying on this software. To the fullest extent permitted by applicable law, the authors and contributors are not liable for loss, damage, downtime, data loss or corruption, security incidents, or indirect, incidental, special or consequential losses arising from its use or inability to use it.

**Statutory rights.** Nothing in this disclaimer excludes or limits any liability, warranty, remedy or right that cannot lawfully be excluded or limited under applicable law, including liability for death or personal injury caused by negligence, fraud or fraudulent misrepresentation, and mandatory consumer rights where applicable. Rights and remedies may vary by jurisdiction.

**Independent community software.** MicroMagic is independently developed community software, not an official Microsoft product or endorsed or supported by Microsoft. Community support is best-effort; there is no guaranteed response time or commitment to continued maintenance.

## Licence

The [MIT licence](LICENSE) is selected for MicroMagic-authored software and accompanying documentation. Public distribution remains subject to confirmation of the rights to distribute all included material. Microsoft management packs, tools and other third-party material remain subject to their respective licence terms and are not relicensed by MicroMagic.

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.

<!-- micromagic-illustrated-guide -->
## Illustrated administration guide

- [PDF guide](docs/MicroMagic_Windows_Update_Health_2.1.0.4.pdf)
- [Editable Word guide](docs/MicroMagic_Windows_Update_Health_2.1.0.4.docx)
