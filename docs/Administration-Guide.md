# Windows Update Health Monitoring — administration guide

**MicroMagic | Source version 2.1.0.4 | Community preview**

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

## Dependencies

Versions referenced in the source manifest; not a tested compatibility matrix.

| Alias | Management pack ID | Referenced version |
| --- | --- | --- |
| Windows | `Microsoft.Windows.Library` | 7.5.8501.0 |
| System | `System.Library` | 7.5.8501.0 |
| Health | `System.Health.Library` | 7.0.8433.0 |

## Workflow inventory

IDs below omit common prefix `Custom.WindowsUpdate.Health.Monitoring.`. Enabled values reflect workflow definitions, not effective configuration after overrides.

### Rules (0)

None.
### Unit monitors (4)

| Display name | ID suffix | Target | Enabled | Key defaults | Alert generation |
| --- | --- | --- | --- | --- | --- |
| Windows Updates - Published age | `UpdateAge.Monitor` | `Windows!Microsoft.Windows.Server.OperatingSystem` | Yes | IntervalSeconds=43200 | Configured; requires enabled monitor |
| Windows Update / servicing - Pending reboot age | `RebootAge.Monitor` | `Windows!Microsoft.Windows.Server.OperatingSystem` | Yes | IntervalSeconds=21600 | Configured; requires enabled monitor |
| Windows Update - Last Automatic Updates scan age | `ScanAge.Monitor` | `Windows!Microsoft.Windows.Server.OperatingSystem` | Yes | IntervalSeconds=43200 | Configured; requires enabled monitor |
| Windows Update - Last successful installation age | `InstallationAge.Monitor` | `Windows!Microsoft.Windows.Server.OperatingSystem` | Yes | IntervalSeconds=86400 | Configured; requires enabled monitor |

### Discoveries (0)

None; existing classes are reused.
### Tasks and views

| Display name | ID suffix | Type |
| --- | --- | --- |
| Diagnostics - List outstanding Windows Updates | `Task.PendingUpdates` | Task |
| Diagnostics - Check Windows Update reboot status | `Task.RebootStatus` | Task |
| Diagnostics - Check Windows Update scan status | `Task.ScanStatus` | Task |
| Diagnostics - List last 10 successful Windows Updates | `Task.InstalledUpdates` | Task |

## Overrideable parameters

Custom parameter declarations and literal workflow defaults. Target-derived values require effective configuration review. Standard Enabled and alert settings may also be available.

| Workflow ID suffix | Custom parameters / defaults |
| --- | --- |
| `UpdateAge.Monitor` | `IntervalSeconds`=`43200`; `SyncTime`=`(empty)`; `WarningTotalDays`=`60`; `WarningSecurityDays`=`-1`; `WarningCriticalDays`=`-1`; `WarningDefinitionDays`=`-1`; `WarningRollupDays`=`-1`; `WarningDriverDays`=`-1`; `WarningOtherDays`=`-1`; `CriticalTotalDays`=`90`; `CriticalSecurityDays`=`-1`; `CriticalCriticalDays`=`-1`; `CriticalDefinitionDays`=`-1`; `CriticalRollupDays`=`-1`; `CriticalDriverDays`=`-1`; `CriticalOtherDays`=`-1`; `ExcludeDefinitions`=`true`; `ExcludeDrivers`=`true`; `ExcludePreviews`=`true`; `ExcludeMSRT`=`true`; `ExcludedKBs`=`(empty)`; `ExcludedTitleRegex`=`(empty)`; `TimeoutSeconds`=`900`; `AllowOfflineFallback`=`true`; `AlertOnOnlineScanFailure`=`false` |
| `RebootAge.Monitor` | `IntervalSeconds`=`21600`; `SyncTime`=`(empty)`; `WarningRebootDays`=`30`; `CriticalRebootDays`=`60`; `IncludeConfigMgrReboot`=`true`; `IncludeComputerRename`=`false`; `IncludePendingFileRenames`=`false`; `FileRenameExcludeRegex`=`(?i)spool`; `TimeoutSeconds`=`120` |
| `ScanAge.Monitor` | `IntervalSeconds`=`43200`; `SyncTime`=`(empty)`; `WarningScanDays`=`60`; `CriticalScanDays`=`90`; `UnknownAsWarning`=`false`; `ConfigMgrAware`=`true`; `TimeoutSeconds`=`120` |
| `InstallationAge.Monitor` | `IntervalSeconds`=`86400`; `SyncTime`=`(empty)`; `WarningInstallationDays`=`60`; `CriticalInstallationDays`=`90`; `IncludeDefinitions`=`false`; `IncludeDrivers`=`false`; `ExcludedTitleRegex`=`(empty)`; `MaxHistoryEntries`=`3000`; `UnknownAsWarning`=`false`; `TimeoutSeconds`=`180` |

## Upgrades and removal

For a compatible sealed upgrade, check dependencies and import the newer sealed MP directly over the installed version. Keep separate unsealed override MPs installed: there is no need to export or reimport them. Compatible releases preserve the MP and workflow IDs and sealing key. Verify effective overrides afterwards. Routine configuration backups are good practice, not an upgrade prerequisite. Bear in mind that removing an MP can remove discovered objects and interrupt monitoring history. If you're moving from an unsealed version to a sealed one, plan that as a separate migration rather than a routine upgrade.

For a compatible sealed upgrade from 2.1.0.3 to 2.1.0.4, leave the existing unsealed override MPs installed and retain their effective settings. Do not remove the installed core or override MPs. After import, verify the installed version and token, effective override values, normal monitoring cycles and expected alerts. A successful import alone does not establish override retention. Allow maintenance mode to end and configuration to reach agents before judging alert behaviour.

See the [release checklist](RELEASE-CHECKLIST.md) for outstanding validation. No sealed binary or verified compatibility matrix has been published.

## A few things to bear in mind

This pack helps you understand update health; it doesn't install updates or certify compliance. Results depend on the Windows Update Agent, its metadata and history, scan policy, permissions and any ConfigMgr integration. If the data is missing or a scan fails, investigate the configured update source before drawing conclusions.

## Disclaimer

**No warranties.** This software and accompanying documentation are provided "as is" and "as available", without warranty, representation or condition of any kind, whether express, implied or statutory. To the fullest extent permitted by applicable law, all implied warranties and conditions, including merchantability, satisfactory quality, fitness for a particular purpose, non-infringement and accuracy, are excluded.

**Test before production.** Thoroughly test the software in a controlled lab, sandbox or staging environment before using it on live systems, real data or production workloads. Review the monitoring configuration, maintain appropriate backups and validate compatibility with your environment.

**Use at your own risk.** You assume responsibility for installing, running and relying on this software. To the fullest extent permitted by applicable law, the authors and contributors are not liable for loss, damage, downtime, data loss or corruption, security incidents, or indirect, incidental, special or consequential losses arising from its use or inability to use it.

**Statutory rights.** Nothing in this disclaimer excludes or limits any liability, warranty, remedy or right that cannot lawfully be excluded or limited under applicable law, including liability for death or personal injury caused by negligence, fraud or fraudulent misrepresentation, and mandatory consumer rights where applicable. Rights and remedies may vary by jurisdiction.

**Independent community software.** MicroMagic is independently developed community software, not an official Microsoft product or endorsed or supported by Microsoft. Community support is best-effort; there is no guaranteed response time or commitment to continued maintenance.
