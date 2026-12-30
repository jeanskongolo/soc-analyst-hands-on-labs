
# Custom Analytics Rule - Azure Diagnostic Settings Changes

## Overview

This Microsoft Sentinel scheduled analytics rule detects successful creation, modification, or deletion of Azure diagnostic settings.

Unauthorized changes to diagnostic settings may affect security visibility and log collection.

## Rule Configuration

| Property | Value |
|---|---|
| Rule Name | SOC-LAB - Azure Diagnostic Settings Changes |
| Rule Type | Scheduled |
| Severity | Low |
| Data Source | AzureActivity |
| MITRE ATT&CK Tactic | Defense Evasion (TA0005) |
| Query Frequency | 5 minutes |
| Lookback Period | 24 hours |
| Alert Threshold | Greater than 0 |
| Event Grouping | Single alert |
| Suppression | 24 hours |
| Incident Creation | Enabled |
| Automated Response | None |
| Final Rule Status | Disabled after testing |

## KQL Detection Logic

```kusto
AzureActivity
| where OperationNameValue in~ (
    "Microsoft.Insights/diagnosticSettings/write",
    "Microsoft.Insights/diagnosticSettings/delete"
)
| where ActivityStatusValue in~ ("Success", "Succeeded")
| project TimeGenerated, OperationNameValue,
    ActivityStatusValue, Caller, ResourceId
```

## Detection Objectives

- Monitor successful diagnostic settings changes.
- Identify the initiating identity.
- Investigate potentially unauthorized logging changes.
- Generate an automated security alert for investigation.

## Testing and Validation

The rule was tested using historical Azure Activity logs.

Microsoft Sentinel successfully generated one alert and one incident based on a diagnostic settings write operation.

## Investigation Outcome

The initiating identity was verified as the authorized Azure Policy system-assigned managed identity.

Classification: Benign Positive

Incident status: Closed

No remediation was required.

## Detection Tuning

Event grouping and suppression were configured to reduce repeated alerts during the controlled lab exercise.

The rule was disabled after successful testing.

## Limitations

- The 24-hour lookback and suppression settings were intended for training.
- Long suppression periods can prevent detection of new events.
- Entity mapping was not configured.
- The rule detects configuration changes but does not independently establish malicious intent.
- Production deployment would require further tuning and validation.
