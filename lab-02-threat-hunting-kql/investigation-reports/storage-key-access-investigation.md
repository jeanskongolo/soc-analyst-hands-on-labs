# Threat Hunting Investigation — Storage Account Key Access

## Case Information

| Field | Details |
|---|---|
| Investigation ID | HUNT-002-01 |
| Analyst | Jeanjaques Kongolo |
| Investigation date | December 31, 2026 |
| Environment | Authorized Azure SOC training lab |
| Data source | AzureActivity |
| Platform | Microsoft Sentinel / Log Analytics |
| Priority | Medium (Training assessment) |
| Status | Pending authorization verification |

## Executive Summary

A successful Azure Storage account key retrieval operation was identified during proactive threat hunting using Kusto Query Language (KQL).

Storage account keys are sensitive credentials that can provide broad access to storage account data.

The investigation correlated related activity records and identified the associated account. No malicious activity was confirmed.

## Detection Details

- Operation: Microsoft.Storage/storageAccounts/listKeys/action
- Event date: December 30, 2026
- Event time: 13:06:48 UTC
- Resource group: PRACTICE-SKILLS
- Operation status: Success
- Caller: Lab owner's account (Redacted)
- Source IP: Redacted
- Successful retrieval operations observed: 1

## Investigation Timeline

| Timestamp (UTC) | Event |
|---|---|
| 13:06:48.665 | Storage account ListKeys operation started |
| 13:06:48.743 | Storage account ListKeys operation succeeded |

Both records shared the same correlation ID and caller identity.

The observed duration was approximately 78 milliseconds.

## Investigation Methodology

1. Established an Azure Activity baseline.
2. Identified storage account key retrieval activity.
3. Filtered successful ListKeys operations.
4. Examined caller and resource information.
5. Extracted the associated correlation ID.
6. Correlated related activity records using KQL.
7. Assessed the security implications of credential access.

## Evidence Collected

- Azure Activity operation baseline.
- Successful storage account key retrieval record.
- Correlated Start and Success records.
- Caller identity and source IP information.
- Resource group information.

Sensitive evidence is redacted from the public portfolio.

## Security Risk Assessment

Unauthorized storage account key retrieval could potentially enable:

- Unauthorized access to storage data.
- Sensitive information exposure.
- Data modification or deletion.
- Unauthorized use of storage credentials.

A successful ListKeys operation alone does not establish that any of these outcomes occurred.

## MITRE ATT&CK Considerations

Potential tactic: Credential Access.

The operation was investigated as potentially sensitive credential-related activity. No adversarial intent was established.

## Investigation Findings

- One successful storage account key retrieval was observed.
- Two activity records represented the same operation.
- The recorded caller matched the lab owner's account.
- Authorization and source IP context were not independently verified.
- Actual use of the retrieved keys was not investigated.
- No malicious activity was confirmed.

## Recommended Next Steps

- Confirm whether the key retrieval was authorized.
- Review associated authentication records, if available.
- Validate source IP and administrative activity context.
- Review applicable Azure RBAC permissions.
- Review storage data-plane logs where available.
- Consider credential rotation if unauthorized access is confirmed.

## Final Classification

Status: Pending authorization verification.

The available evidence confirms that the sensitive operation occurred but is insufficient to determine whether it was malicious or fully authorized.

No containment or remediation actions were performed during this training investigation.

## Lessons Learned

- Sensitive administrative operations warrant contextual analysis.
- Successful operations are not automatically legitimate.
- Correlation IDs help distinguish individual operations from multiple log records.
- Analysts should avoid premature incident classification.
- Investigative limitations should be documented transparently.

## Disclaimer

This investigation was performed in an authorized personal Azure training environment for SOC Analyst skill development and Microsoft SC-200 preparation.
