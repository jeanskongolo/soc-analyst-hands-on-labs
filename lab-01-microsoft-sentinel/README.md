
# Lab 01 - Microsoft Sentinel and Incident Response

## Project Overview

This hands-on project demonstrates the deployment of a cloud-based security monitoring environment using Microsoft Sentinel, Azure Log Analytics, and Microsoft Defender.

The objective was to collect real Azure activity logs, perform threat hunting using KQL, create an automated detection rule, and investigate a security incident from detection through resolution.

**Completion Date:** December 30, 2026  
**Status:** Completed  
**Environment:** Authorized Personal Azure Lab

## Technologies Used

- Microsoft Sentinel
- Microsoft Defender Portal
- Azure Log Analytics
- Azure Activity Logs
- Azure Policy
- Managed Identities
- Kusto Query Language (KQL)
- Azure CLI
- PowerShell
- MITRE ATT&CK Framework

## Lab Architecture

Azure Subscription  
↓  
Azure Activity Logs  
↓  
Diagnostic Settings / Azure Policy  
↓  
Log Analytics Workspace  
↓  
Microsoft Sentinel Analytics Rule  
↓  
Security Alert and Incident  
↓  
SOC Analyst Investigation and Resolution

## Environment Configuration

| Component | Configuration |
|---|---|
| Resource Group | RG-SOC-LAB |
| Log Analytics Workspace | LAW-SOC-LAB |
| Azure Region | East US 2 |
| SIEM | Microsoft Sentinel |
| Data Connector | Azure Activity |
| Daily Ingestion Cap | 0.1 GB |
| Managed Identity | System-assigned |

## Phase 1 - SIEM Deployment

- Created a dedicated SOC resource group.
- Deployed a Log Analytics workspace.
- Enabled Microsoft Sentinel.
- Resolved Microsoft Defender portal authentication issues.
- Configured Azure Activity data connector.
- Assigned Azure Policy to deploy diagnostic settings.
- Verified log ingestion and connector health.

## Phase 2 - KQL Threat Hunting

Completed nine KQL exercises covering:

- Basic query execution
- Azure Activity log inspection
- Event filtering and sorting
- Failed operation investigation
- Event aggregation
- Resource group activity analysis
- Time-based activity visualization
- RBAC role assignment hunting
- Resource deletion hunting

## Phase 3 - Custom Detection Engineering

Created a scheduled analytics rule to detect successful changes to Azure diagnostic settings.

| Setting | Configuration |
|---|---|
| Rule Name | SOC-LAB - Azure Diagnostic Settings Changes |
| Severity | Low |
| MITRE ATT&CK Tactic | Defense Evasion |
| Query Frequency | 5 minutes |
| Lookback Period | 24 hours |
| Alert Threshold | Greater than 0 |
| Event Grouping | Single alert |
| Suppression | 24 hours |
| Incident Creation | Enabled |

The scheduling and suppression settings were selected for a controlled training exercise, not production deployment.

## Phase 4 - Security Incident Investigation

Microsoft Sentinel automatically generated a security alert and incident from historical Azure activity.

Investigation activities:

1. Reviewed the incident and accepted ownership.
2. Changed the incident status to Open.
3. Examined the security alert and underlying event.
4. Identified a successful diagnostic settings write operation.
5. Correlated the Caller ID with the Azure Policy managed identity.
6. Verified enabled diagnostic log categories.
7. Confirmed the destination Log Analytics workspace.
8. Documented investigation findings.
9. Classified the incident as Benign Positive.
10. Closed the incident and verified alert resolution.

## Incident Summary

| Property | Finding |
|---|---|
| Incident ID | 1 |
| Severity | Low |
| Detection Source | Microsoft Sentinel |
| Operation | Diagnostic Settings Write |
| Root Cause | Authorized Azure Policy Deployment |
| Classification | Benign Positive |
| Remediation | Not Required |
| Final Status | Closed |
| Active Alerts | 0 |

## Results

- Successfully deployed a functional SIEM lab.
- Verified real Azure Activity log ingestion.
- Created one custom automated detection rule.
- Successfully investigated and resolved one security incident.
- Disabled the temporary detection rule after testing.
- Retained the SOC workspace for future exercises.

## Lessons Learned

- Security alerts require investigation before classification.
- Legitimate administrative activity can trigger security alerts.
- KQL supports efficient log filtering and threat hunting.
- Managed identity correlation helps establish event context.
- Detection tuning reduces unnecessary alerts.
- Investigation documentation supports accountability and auditing.

## Limitations

This exercise used real Azure telemetry from authorized administrative activity, not an actual cyberattack.

Entity mapping and automated remediation were intentionally not configured. No production incident response experience is claimed.

## Security and Privacy

Sensitive account information, subscription identifiers, tenant identifiers, and identity IDs are removed from publicly shared screenshots.

## Evidence

Sanitized screenshots, KQL queries, analytics rule documentation, and incident reports will be maintained in this project directory.
