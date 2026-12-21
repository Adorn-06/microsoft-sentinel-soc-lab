# Microsoft Sentinel SOC Monitoring Lab

A hands-on Microsoft Sentinel lab demonstrating Windows security-event collection, SIEM investigation, KQL-based detection development, incident review, and workbook visualisation.

## Project overview

This repository documents a lab built with Microsoft Sentinel, a Log Analytics workspace, Azure Arc, Azure Monitor Agent (AMA), Windows Security Events, Data Collection Rules (DCRs), Kusto Query Language (KQL), analytics-rule design, incidents, and workbooks.

**Detection scenarios represented in the supplied evidence**
- Repeated failed Windows logons / RDP brute-force investigation (Event ID `4625`).
- Privilege-escalation investigation (incident evidence supplied; the KQL file provides a documented `4672` starting point).
- Defence-evasion investigation through Windows Security audit-log clearing (Event ID `1102`).

> **Evidence accuracy:** The screenshots demonstrate selected setup steps, queries, incidents and workbook outputs. The repository includes reusable KQL detection templates and rule-creation instructions. A KQL file is not proof that a scheduled analytics rule was saved, enabled, or fired. Validate each rule in your own workspace before describing it as operational.

## Repository structure

```text
.
├── README.md
├── docs/
│   ├── PROJECT-DOCUMENTATION.md
│   ├── ANALYTICS-RULES.md
│   ├── EVIDENCE-INDEX.md
│   └── architecture.png
├── KQL/
│   ├── 01-rdp-brute-force-detection.kql
│   ├── 02-privilege-escalation-special-privileges.kql
│   ├── 03-defence-evasion-security-log-cleared.kql
│   ├── 04-failed-logon-investigation.kql
│   └── 05-incident-severity-workbook.kql
└── evidence/
    ├── setup/
    ├── detections/
    └── workbooks/
```

## Architecture

![Microsoft Sentinel lab architecture](docs/architecture.png)

The lab flow is:

1. Create an Azure resource group and Log Analytics workspace.
2. Enable Microsoft Sentinel on the workspace.
3. Onboard the Windows endpoint using Azure Arc where required.
4. Install Azure Monitor Agent and configure a Data Collection Rule.
5. Collect Windows Security Events in the workspace.
6. Query and investigate events using KQL.
7. Create scheduled analytics rules and review generated incidents.
8. Build workbook views for incident and event summaries.

## Detection and query files

| Scenario | Windows event / table | KQL file |
|---|---|---|
| Failed logons / brute-force pattern | `SecurityEvent`, Event ID `4625` | [01-rdp-brute-force-detection.kql](KQL/01-rdp-brute-force-detection.kql) |
| Special privileges assigned | `SecurityEvent`, Event ID `4672` | [02-privilege-escalation-special-privileges.kql](KQL/02-privilege-escalation-special-privileges.kql) |
| Security audit log cleared | `SecurityEvent`, Event ID `1102` | [03-defence-evasion-security-log-cleared.kql](KQL/03-defence-evasion-security-log-cleared.kql) |
| Failed-logon investigation | `SecurityEvent`, Event ID `4625` | [04-failed-logon-investigation.kql](KQL/04-failed-logon-investigation.kql) |
| Incident severity workbook | `SecurityIncident` | [05-incident-severity-workbook.kql](KQL/05-incident-severity-workbook.kql) |

## Analytics-rule configuration

Follow [Analytics Rule Configuration](docs/ANALYTICS-RULES.md) for the Sentinel portal workflow, query scheduling, entity mapping, alert grouping, incident settings, and validation checklist.

## Documentation and evidence

- [Full project documentation](docs/PROJECT-DOCUMENTATION.md)
- [Analytics-rule configuration](docs/ANALYTICS-RULES.md)
- [Screenshot evidence index](docs/EVIDENCE-INDEX.md)

Screenshots are organised by setup, detections, and workbooks. Browser chrome and some portal identity areas have been blurred for safer public sharing. Review all screenshots for personal or tenant information before publishing.

## Lab scope and safety

This is a controlled learning environment. Generate test events only on systems you own or are explicitly authorised to assess. Do not copy real credentials, subscription identifiers, tenant identifiers, public IP addresses, or sensitive event data into a public repository.

## Tools and technologies

- Microsoft Sentinel
- Azure Log Analytics
- Azure Arc
- Azure Monitor Agent (AMA)
- Data Collection Rules (DCR)
- Windows Security Event Log
- Kusto Query Language (KQL)
- Microsoft Defender incident experience / Sentinel incident investigation

## Notes

- Event field availability can vary with the selected Windows event collection method and connector configuration. Confirm the schema in **Logs** before deploying a rule.
- `TargetUserName`, `IpAddress`, `SubjectUserName`, `PrivilegeList`, and `Computer` are used in the supplied queries where appropriate; adjust them to match the actual workspace schema.
- The privilege-escalation query is a starting point for reviewing Event ID `4672`; the event can occur during legitimate administrative activity and should not be treated as malicious by itself.
