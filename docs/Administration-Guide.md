# Windows Update Health Monitoring — administration guide

**MicroMagic | Source version 2.1.0.3 | Pre-release**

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

Keep MP and workflow IDs and the sealing key stable across compatible releases. Back up overrides, confirm dependencies, and validate clean import and in-place upgrade. Removing the MP can remove discovered objects and interrupt monitoring history. Plan a separate migration when moving from unsealed to sealed.

See the [release checklist](RELEASE-CHECKLIST.md) for outstanding validation. No sealed binary or verified compatibility matrix has been published.
