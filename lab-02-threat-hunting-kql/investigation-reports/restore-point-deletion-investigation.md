# Threat Hunting Investigation — Azure Restore Point Deletion

## Case Information

| Field | Details |
|---|---|
| Investigation ID | HUNT-002-02 |
| Analyst | Jeanjaques Kongolo |
| Investigation date | December 31, 2026 |
| Environment | Authorized Azure SOC training lab |
| Data source | AzureActivity |
| Platform | Microsoft Sentinel / Log Analytics |
| Initial priority | Medium (Training assessment) |
| Recommended classification | Benign Positive |
| Status | Investigation completed |

## Executive Summary

During proactive threat hunting, two successful Azure restore point deletion records were identified.

Because unauthorized deletion of recovery resources could affect business continuity and disaster recovery, the activity was investigated using advanced KQL queries, service principal verification, and Azure Backup job analysis.

The collected evidence strongly supports routine Azure Backup maintenance rather than malicious resource deletion.

## Detection Details

- Operation: Microsoft.Compute/restorePointCollections/restorePoints/delete
- Date: December 31, 2026
- Successful deletion records: 2
- Resource group: AZUREBACKUPRG_EASTUS2_1
- Caller: Service principal (Identifier redacted)
- Source IP: Redacted

## Investigation Methodology

1. Hunted for successful Azure resource deletion operations.
2. Identified two restore point deletion records.
3. Extracted the associated caller identity.
4. Analyzed historical activity associated with the caller.
5. Verified the service principal using Azure CLI.
6. Reviewed Recovery Services Vault backup jobs.
7. Compared backup job timing with deletion activity.
8. Assessed the evidence and determined a recommended classification.

## Caller Behavior Analysis

| Operation category | Event records |
|---|---:|
| Restore point begin access | 12 |
| Restore point end access | 12 |
| Restore point deletion | 6 |
| Restore point write | 6 |
| Retrieve SAS URIs | 4 |
| Total | 40 |

All observed activity records were associated with restore point operations in the Azure Backup resource group.

Event records may represent different stages of the same administrative operation.

## Service Principal Verification

The caller identity was investigated using the following read-only Azure CLI command:

    az ad sp show --id "CALLER-ID" --query "{DisplayName:displayName,AppId:appId,ServicePrincipalType:servicePrincipalType}" -o table

### Results

- Display name: Backup Management Service
- Service principal type: Application
- Application identifier: Redacted
- Caller identifier: Redacted

The identity verification provided additional evidence supporting Azure Backup-related activity.

## Backup Job Verification

| Field | Result |
|---|---|
| Recovery Services Vault | AZ104-Recovery-Vault |
| Protected workload | AZ104-WINDOWS-01 |
| Workload type | Azure Virtual Machine |
| Operation | Backup |
| Status | Completed |
| Job progress | 100% |
| Duration | 59 minutes 17 seconds |

## Investigation Timeline

Date: December 31, 2026.

Times are Eastern Standard Time, assuming the backup portal displays local time.

| Time | Activity |
|---|---|
| 03:46:00 AM | Azure Backup job started |
| 03:46:11 AM | First restore point deletion recorded |
| 03:46:41 AM | Second restore point deletion recorded |
| 04:45:17 AM | Azure Backup job completed |

The restore point deletion records occurred shortly after the backup job started.

## Backup Task Verification

| Backup task | Status | Duration |
|---|---|---|
| Take Snapshot | Completed | 00:09:08 |
| Transfer data to vault | Completed | 00:48:33 |
| Validate Backup | Completed | 00:00:30 |

All displayed backup subtasks completed successfully.

## Security Risk Assessment

Unauthorized deletion of recovery resources could potentially:

- Reduce available recovery capabilities.
- Disrupt disaster recovery operations.
- Affect business continuity.
- Support destructive or ransomware-related activity.

However, deletion operations can also occur during legitimate backup lifecycle management.

## MITRE ATT&CK Considerations

- Potential tactic: Impact
- Potential technique: Inhibit System Recovery (T1490)

This mapping describes the potential adversarial use of recovery resource deletion. It does not establish that the observed activity was malicious.

## Evidence Supporting the Assessment

- Verified Backup Management Service identity.
- Forty backup-related activity records.
- Consistent Azure Backup resource group.
- Backup job timing consistent with deletion events.
- Successfully completed backup job.
- Successfully completed backup validation.

## Investigation Limitations

A direct correlation-ID match between the deletion events and the completed backup job was not established.

The exact backup retention or cleanup mechanism responsible for the deletions was not independently verified.

The assessment is based on the available identity, behavioral, and timing evidence.

## Final Assessment

- Recommended classification: Benign Positive
- Likely root cause: Routine Azure Backup maintenance
- Malicious activity confirmed: No
- Recommended response: No immediate remediation

The investigation identified a legitimate-looking operational pattern supported by multiple evidence sources.

## Lessons Learned

- Resource deletion events require contextual investigation.
- Automated backup services can generate sensitive administrative events.
- Service principal verification helps establish identity context.
- Activity baselines support security investigations.
- Multiple evidence sources improve classification confidence.
- Investigation conclusions should acknowledge remaining uncertainty.

## Disclaimer

This investigation was conducted in an authorized personal Azure training environment.

No actual cyberattack was confirmed, and no production resources were modified or deleted during the investigation.
