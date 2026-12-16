<p align="center"><img src="https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.WindowsUpdate.Health/82015436bcea370c70ec92a900e7ecaa665d4716/assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | SCOM Windows Update Health Management Pack

> **Smarter monitoring. Less noise. More control.**

Free Windows Update monitoring for Microsoft System Center Operations Manager (SCOM). Monitor outstanding update age, pending reboots, last successful update scans and installation freshness on Windows Server, with configurable thresholds and diagnostic tasks.

**[⬇ Download the sealed management pack and PDF guide (ZIP)](https://github.com/MicroMagic-Labs/SCOM.WindowsUpdate.Health/releases/download/v2.1.0.6/WindowsUpdate.Health.Monitoring-2.1.0.6.zip)**

[Download the sealed management pack only (.mp)](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.WindowsUpdate.Health/main/WindowsUpdate.Health.Monitoring.mp)

**Release version:** 2.1.0.6

## Why this management pack exists

Knowing that a server is missing ten updates is useful, but knowing that one of those updates has been outstanding for months is often much more useful. And a server with no outstanding updates isn't necessarily healthy if it hasn't scanned or installed anything recently.

This pack brings those different questions together in SCOM, so you can focus on the age and health of updates rather than chasing a number.

## Design and features

- **Outstanding updates:** Measures age using the publication/revision date (`LastDeploymentChangeTime`) exposed by the Windows Update Agent and configured update source. This is not necessarily the date the update first became applicable to a server.
- **Pending reboots:** Tracks how long a reboot has been pending, with optional ConfigMgr, computer rename and pending file rename checks.
- **Scan and installation health:** Monitors the age of scans and successful installations separately, with ConfigMgr-aware scan handling.
- **Diagnostics:** Four tasks help you investigate what is happening without having to start from scratch.

An online update search can fall back to locally cached metadata. By default, an online search failure alone won't raise an alert if the offline fallback is usable. That helps avoid unnecessary noise, but cached data may be out of date and does not prove the update service is reachable.

## Screenshots and monitoring examples

These genuine SCOM alert examples show the information available to administrators. Server names have been redacted. Alert severity depends on the effective monitoring thresholds; the examples may use overrides rather than the supplied defaults.

### Outstanding Windows Update age

See the number of threshold breaches and the overdue update's classification, KB number, published age and title.

![SCOM Windows Update published-age alert showing an overdue security update](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.WindowsUpdate.Health/519253844bb0ce71d1c4a76f4d19145fc4b5a3b3/assets/screenshots/outstanding-update-age.png)

### Last successful automatic update scan

**Windows Update Health - Last Automatic Updates scan age** shows when the last successful scan ran and how many days have passed.

![SCOM alert showing the age and timestamp of the last successful automatic update scan](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.WindowsUpdate.Health/0f51405fbcad67d718f0bceb3188527d3818e72c/assets/screenshots/last-automatic-update-scan.png)

### Last successful update installation

Identify stale update installation activity, including the last qualifying successful installation, update details and installation client.

![SCOM alert showing the last successful Windows Update installation and update details](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.WindowsUpdate.Health/519253844bb0ce71d1c4a76f4d19145fc4b5a3b3/assets/screenshots/last-successful-installation.png)

### Diagnostic tasks

Select a Windows Server Operating System object in SCOM. Under **Windows Operating System Tasks**, the four read-only **Diagnostics** tasks let you check reboot and scan status, list the last 10 successful updates, and see which updates are outstanding.

<img src="https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.WindowsUpdate.Health/0f51405fbcad67d718f0bceb3188527d3818e72c/assets/screenshots/diagnostic-tasks.png" width="404" alt="Windows Operating System Tasks pane showing the four Windows Update diagnostic tasks">

## Changelog

| Version | Date | Change type | What changed |
| --- | --- | --- | --- |
| 2.1.0.6 | 12 Dec 2026 | Alert titles | Matched alert titles to the four monitor names and shortened the pack description. Monitoring logic and thresholds stayed the same. |
| 2.1.0.5 | 12 Dec 2026 | Internal test | Added the Windows Update Health prefix to all four monitor names. |
| 2.1.0.4 | 10 Dec 2026 | First public release | Corrected the descriptions to show that all four monitors were already enabled. Verified that existing overrides survived the upgrade from 2.1.0.3. |
| 2.1.0.3 | 9 Dec 2026 | Initial source | Monitored update publication age, pending reboots, automatic scans and successful installations. |

## Default monitoring configuration

| Workflow type | Total | Enabled by default |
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

See the [administration guide (PDF)](MicroMagic_Windows_Update_Health_2.1.0.6.pdf) for setup instructions and monitoring details.

## Downloads and releases

All four monitor names and alert titles now start with Windows Update Health. The pack description is shorter. Monitoring logic, defaults and override parameters are unchanged. Keep existing override packs installed during a compatible upgrade. If you filter alerts by title, update those filters to use the new names.

- [Releases](https://github.com/MicroMagic-Labs/SCOM.WindowsUpdate.Health/releases) — sealed management packs and SHA-256 checksums.

Obtain the prerequisites listed in the administration guide from their original publishers. The release ZIP contains the sealed MicroMagic pack, its guide, release notes, MIT licence and checksums. Test the pack in a development management group before rolling it out.

## Limitations

This pack helps you understand update health; it doesn't install updates or certify compliance. Results depend on the Windows Update Agent, its metadata and history, scan policy, permissions and any ConfigMgr integration. If the data is missing or a scan fails, investigate the configured update source before drawing conclusions.

## Feedback

Found a bug, spotted something that could be better, or have an idea for a useful addition? We'd love to hear from you. Open a GitHub issue with the MP version, SCOM version and update rollup, target OS, effective workflow configuration, and what you expected versus what actually happened. Please sanitise diagnostics before sharing them and leave out identifying information and secrets.

☕ If these free management packs have helped you, you can [buy me a coffee](https://buymeacoffee.com/micromagic) to support continued development.

## Disclaimer

**No warranties.** This software and accompanying documentation are provided "as is" and "as available", without warranty, representation or condition of any kind, whether express, implied or statutory. To the fullest extent permitted by applicable law, all implied warranties and conditions, including merchantability, satisfactory quality, fitness for a particular purpose, non-infringement and accuracy, are excluded.

**Test before production.** Thoroughly test the software in a controlled lab, sandbox or staging environment before using it on live systems, real data or production workloads. Review the monitoring configuration, maintain appropriate backups and validate compatibility with your environment.

**Use at your own risk.** You assume responsibility for installing, running and relying on this software. To the fullest extent permitted by applicable law, the authors and contributors are not liable for loss, damage, downtime, data loss or corruption, security incidents, or indirect, incidental, special or consequential losses arising from its use or inability to use it.

**Statutory rights.** Nothing in this disclaimer excludes or limits any liability, warranty, remedy or right that cannot lawfully be excluded or limited under applicable law, including liability for death or personal injury caused by negligence, fraud or fraudulent misrepresentation, and mandatory consumer rights where applicable. Rights and remedies may vary by jurisdiction.

**Independent community software.** MicroMagic is independently developed community software, not an official Microsoft product or endorsed or supported by Microsoft. Community support is best-effort; there is no guaranteed response time or commitment to continued maintenance.

## Licence

The MIT licence covers MicroMagic-authored software and accompanying documentation. Obtain Microsoft management packs and other prerequisites separately under the terms of their original publishers.

<details>
<summary>MIT licence terms</summary>

MIT License

Copyright (c) 2026 MicroMagic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</details>

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.
