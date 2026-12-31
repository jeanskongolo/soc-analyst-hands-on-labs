# Lab 02 — Threat Hunting & Advanced KQL

## Overview

This hands-on cybersecurity lab focuses on proactive threat hunting, advanced Kusto Query Language (KQL), security event correlation, identity verification, and investigation of potentially suspicious Azure administrative activities.

The lab was conducted in an authorized personal Azure training environment using real Azure Activity logs as part of Microsoft SC-200 preparation.

## Lab Information

- Completion date: December 31, 2026
- Platform: Microsoft Azure
- SIEM: Microsoft Sentinel
- Workspace: LAW-SOC-LAB
- Data source: AzureActivity
- Query language: KQL

## Objectives

- Establish a baseline of normal Azure activity.
- Hunt for failed administrative operations.
- Investigate sensitive storage account key access.
- Detect potential Azure RBAC privilege escalation.
- Investigate resource deletion activity.
- Correlate related security events.
- Verify service principal identities using Azure CLI.
- Visualize security activity patterns.
- Document evidence-based security assessments.

## Tools and Technologies

- Microsoft Sentinel
- Azure Monitor
- Log Analytics
- Kusto Query Language (KQL)
- Microsoft Entra ID
- Azure CLI
- Azure PowerShell Cloud Shell
- Azure Backup
- Recovery Services Vault
- MITRE ATT&CK Framework
- GitHub

## KQL Skills Practiced

- where
- project
- summarize
- count()
- countif()
- min() and max()
- ago()
- order by
- take
- let
- distinct
- isnotempty()
- in and in~
- =~
- endswith
- bin()
- render timechart

## Investigation Results

| Investigation | Results |
|---|---|
| Log ingestion verification | 25 events within 24 hours |
| Activity status analysis | 9 successful event records |
| Failed operation hunting | No matching failed operations |
| Operation activity baseline | 53 event records across the top 10 operations |
| Storage account key access | 1 successful retrieval operation |
| Event correlation | 2 related records: Start and Success |
| Azure RBAC privilege escalation hunt | No matching successful changes |
| Resource deletion hunt | 2 successful restore point deletion records |
| Deletion caller behavior | 40 backup-related event records |
| Service principal verification | Backup Management Service |
| Backup job verification | Completed successfully |
| Activity visualization | Peak of 18 events per hour |
| Security monitoring changes | 3 successful configuration change records |

## Investigation 01 — Storage Account Key Access

A successful storage account ListKeys operation was identified during the threat hunting exercise.

### Findings

- The operation was associated with the lab owner's account.
- Two activity records shared the same correlation ID.
- The operation progressed from Start to Success.
- The observed operation duration was approximately 78 milliseconds.

### Assessment

Storage account key retrieval is a security-sensitive administrative operation.

The related activity records were successfully correlated. However, authorization and source IP context were not independently verified.

Classification: Pending authorization verification.

## Investigation 02 — Azure Restore Point Deletion

Two successful restore point deletion records were identified in the Azure Backup resource group.

### Investigation Process

1. Detected successful resource deletion events using KQL.
2. Analyzed the associated caller's historical behavior.
3. Identified 40 backup-related activity records.
4. Resolved the caller identity using Azure CLI.
5. Identified the Backup Management Service service principal.
6. Reviewed Recovery Services Vault backup jobs.
7. Compared the backup job timeline with the deletion events.
8. Confirmed successful completion of the backup job.

### Investigation Timeline

All times below are Eastern Standard Time, assuming the backup portal displays local time.

| Time | Activity |
|---|---|
| 03:46:00 AM | Azure Backup job started |
| 03:46:11 AM | First restore point deletion recorded |
| 03:46:41 AM | Second restore point deletion recorded |
| 04:45:17 AM | Azure Backup job completed |

### Backup Verification

- Virtual machine: AZ104-WINDOWS-01
- Snapshot creation: Completed
- Data transfer to vault: Completed
- Backup validation: Completed
- Overall backup status: Completed
- Job duration: 59 minutes and 17 seconds

### Final Assessment

Recommended classification: Benign Positive.

The verified service identity, consistent backup-related behavior, and matching backup job timeline strongly support routine Azure Backup maintenance.

A direct correlation-ID match between the backup job and deletion events was not established.

Recommended response: No immediate remediation based on available evidence.

## Investigation 03 — Security Monitoring Changes

The threat hunting query identified:

- Two successful Microsoft Sentinel analytics rule write records.
- One successful diagnostic settings write record.
- No matching successful analytics rule deletion records.
- No matching successful diagnostic settings deletion records.

These findings are consistent with the previous Microsoft Sentinel training lab.

## MITRE ATT&CK Mapping

Potential adversarial behaviors considered during this lab:

| Tactic | Hunting focus |
|---|---|
| Credential Access | Storage account key access |
| Privilege Escalation | Azure RBAC modifications |
| Defense Evasion | Diagnostic settings and analytics rule changes |
| Impact | Unauthorized resource deletion |

These mappings describe potential malicious uses of the monitored operations. They do not establish that an attack occurred.

## Lessons Learned

- Successful administrative operations can still warrant investigation.
- Multiple activity records may describe a single operation.
- Correlation IDs help connect related events.
- Service principal verification provides important investigation context.
- Legitimate automation can generate potentially suspicious activity.
- Security classification should be based on evidence rather than assumptions.
- Zero query results do not prove the absence of threats.
- Activity baselines require sufficient historical data.

## Repository Structure

- kql-queries/ — Threat hunting queries
- investigation-reports/ — Security investigation documentation
- screenshots/ — Sanitized visual evidence

## Lab Limitations

- The environment contains limited historical log data.
- Investigations primarily used Azure Activity control-plane logs.
- Authentication and endpoint telemetry were outside this lab's scope.
- No live cyberattack or unauthorized access was confirmed.
- No production incident response actions were performed.

## Privacy and Authorization

All activities were conducted within an authorized personal Azure training environment.

Published evidence should be sanitized to remove personal email addresses, subscription identifiers, IP addresses, application identifiers, and sensitive identity information.

## Skills Demonstrated

- Proactive threat hunting
- Advanced KQL analysis
- Security event correlation
- Cloud identity investigation
- Azure RBAC security monitoring
- Backup activity verification
- Evidence-based security assessment
- Technical investigation documentation

## Lab Status

Technical exercises: Completed.

Portfolio documentation and evidence: In progress.

This lab contributes to practical SOC Analyst development and Microsoft SC-200 certification preparation.
