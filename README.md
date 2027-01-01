
# SOC Analyst Hands-On Labs

## About Me

Microsoft Certified Azure Administrator (AZ-104) and Azure Fundamentals (AZ-900), expanding my technical skills into cloud security, security operations, threat detection, and incident response.

This repository documents my hands-on cybersecurity training and preparation for the Microsoft SC-200 certification.

## Technical Skills

- Microsoft Sentinel (SIEM)
- Microsoft Defender Portal
- Kusto Query Language (KQL)
- Azure Log Analytics
- Azure Activity Log Monitoring
- Threat Hunting
- Security Alert Investigation
- Incident Triage and Response
- MITRE ATT&CK Framework
- Azure Policy and Managed Identities
- Azure CLI and PowerShell

## Hands-On Projects

| Lab | Project | Status |
|---|---|---|
| 01 | [Microsoft Sentinel and Incident Response](./lab-01-microsoft-sentinel) | Completed |
| 02 | [Threat Hunting and Advanced KQL](./lab-02-threat-hunting-kql) | Completed |
| 03 | Microsoft Entra ID Security Monitoring | Next |
| 04 | Windows Endpoint Security Monitoring | Planned |
| 05 | Microsoft Defender for Endpoint | Planned |
| 06 | Network Security Analysis | Planned |
| 07 | Threat Intelligence and MITRE ATT&CK | Planned |
| 08 | SOAR and Automated Incident Response | Planned |
| 09 | Controlled Attack Detection | Planned |
| 10 | Final SOC Analyst Project | Planned |


## Lab 01 - Microsoft Sentinel and Incident Response

Completed December 30, 2026.

- Deployed Microsoft Sentinel and Log Analytics.
- Configured Azure Activity log ingestion.
- Executed nine KQL exercises using real Azure telemetry.
- Created and tested a custom scheduled analytics rule.
- Investigated an automatically generated security incident.
- Verified the initiating managed identity through Azure CLI.
- Classified the incident as Benign Positive.
- Documented findings and successfully closed the incident.
- Disabled the temporary detection rule after testing.

## Certifications

- Microsoft Certified: Azure Administrator Associate (AZ-104)
- Microsoft Certified: Azure Fundamentals (AZ-900)
- Microsoft Security Operations Analyst (SC-200) - In preparation

## Security and Privacy

All exercises are conducted in an authorized personal Azure lab environment. Sensitive identifiers are removed from public evidence.

These projects represent hands-on training, not production SOC employment experience.

## Lab 02 - Threat Hunting and Advanced KQL

Technical exercises completed December 31, 2026.
Portfolio documented January 1, 2027.

- Executed 11 advanced KQL threat hunting queries.
- Established an Azure Activity baseline.
- Investigated sensitive storage account key retrieval.
- Correlated related security event records.
- Hunted for potential Azure RBAC privilege escalation.
- Investigated successful restore point deletions.
- Analyzed 40 backup-related activity records.
- Verified the Backup Management Service identity using Azure CLI.
- Correlated deletion activity with a completed Azure Backup job.
- Developed activity timeline visualizations.
- Investigated security monitoring configuration changes.
- Documented two professional threat hunting investigation reports.
- Published 14 evidence screenshots.

### Investigation Outcomes

- Storage account key retrieval: Pending authorization verification.
- Restore point deletion: Recommended Benign Positive classification based on identity, behavior, and timing evidence.
- No malicious activity was confirmed during the lab.

[View Lab 02 Documentation](./lab-02-threat-hunting-kql)

## Portfolio Progress

- 2 hands-on SOC Analyst labs completed.
- 20 KQL queries documented.
- 3 security investigation reports.
- 34 evidence screenshots.
- Microsoft SC-200 certification preparation in progress.

All investigations were conducted in an authorized personal Azure training environment.
