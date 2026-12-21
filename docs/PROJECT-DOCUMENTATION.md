# Microsoft Sentinel SOC Monitoring Lab – Project Documentation

## 1\. Project summary

This project documents the configuration and use of Microsoft Sentinel as a cloud-native Security Information and Event Management (SIEM) platform for collecting Windows security telemetry, querying events with Kusto Query Language (KQL), reviewing security incidents, and presenting monitoring results through workbooks.

The supplied evidence covers Azure resource provisioning, Log Analytics workspace creation, Sentinel enablement, Azure Arc and Azure Monitor Agent onboarding, data connector and Data Collection Rule configuration, event queries, incident records, and workbook visualisations.

## 2\. Objectives

* Establish a Log Analytics workspace and enable Microsoft Sentinel.
* Connect a Windows endpoint and collect security event telemetry.
* Validate the arrival of Windows Security Events.
* Use KQL to investigate failed logons and security-log clearing.
* Document analytical-rule configurations for brute-force patterns, privilege-related activity, and defence evasion.
* Review generated incidents and summarise event information in workbooks.

## 3\. Lab architecture

!\[Microsoft Sentinel SOC lab architecture](architecture.png)

The endpoint forwards selected Windows event data through Azure Monitor Agent and a Data Collection Rule to the Log Analytics workspace. Microsoft Sentinel uses the workspace data for KQL investigation, analytics rules, incident management, and workbook visualisation.

## 4\. Environment and components

|Component|Role|
|-|-|
|Microsoft Azure resource group|Logical container for lab resources|
|Log Analytics workspace|Stores collected log data|
|Microsoft Sentinel|SIEM monitoring, analytics, incidents, workbooks|
|Azure Arc|Onboarding and management path for the lab endpoint|
|Azure Monitor Agent|Collects configured endpoint telemetry|
|Data Collection Rule|Defines which data is collected and where it is sent|
|Windows Security Events|Authentication and audit event source|
|KQL|Search, filter, aggregate, and investigate telemetry|

Use the actual resource names and versions from your environment when reproducing the lab. Do not publish subscription IDs, tenant IDs, credentials, or sensitive endpoint information.

## 5\. Configuration procedure

### 5.1 Create the resource group

1. Sign in to the Azure portal.
2. Open **Resource groups** and select **Create**.
3. Select the subscription and region used for the lab.
4. Enter a resource-group name and create the resource group.
5. Confirm that the resource group appears in the Azure portal.

Evidence: evidence/setup/01-create-resource-group.png` and `02-resource-group-overview.png.

### 5.2 Create the Log Analytics workspace

1. In the Azure portal, create a **Log Analytics workspace**.
2. Select the lab subscription, resource group, region, and workspace name.
3. Review the configuration and create the workspace.
4. Open the workspace and verify that its overview is available.

Evidence: evidence/setup/03-log-analytics-workspace.png.

### 5.3 Enable Microsoft Sentinel

1. Open Microsoft Sentinel in the Azure portal.
2. Select the Log Analytics workspace created for the lab.
3. Add Microsoft Sentinel to the workspace.
4. Confirm that the workspace opens in the Sentinel experience.

Evidence: evidence/setup/04-enable-microsoft-sentinel.png.

### 5.4 Onboard the Windows endpoint

The supplied screenshots show Azure Arc onboarding and agent installation steps.

1. Open Azure Arc and select the server onboarding workflow.
2. Follow the generated onboarding instructions on the authorised Windows endpoint.
3. Confirm that the machine appears as connected in Azure Arc.
4. Install Azure Monitor Agent using the supported portal workflow.
5. Confirm the agent installation and connection status.

Evidence: setup screenshots 05 through 09.

### 5.5 Configure the Windows Security Events connector and DCR

1. In Microsoft Sentinel, open **Content hub** and review the relevant Windows security content solution.
2. Open **Data connectors** and select the applicable Windows Security Events connector.
3. Follow the connector workflow for the endpoint and collection method.
4. Create or select a Data Collection Rule.
5. Select the Windows Security Events data source and the required event collection level/categories.
6. Set the destination to the Log Analytics workspace.
7. Associate the DCR with the intended endpoint.
8. Verify the DCR association and confirm that events are arriving.

Evidence: setup screenshots 10 through 15.

### 5.6 Verify event ingestion

Open **Microsoft Sentinel → Logs** and run:

kql
SecurityEvent
| where TimeGenerated > ago(1h)
| take 20


To inspect failed logons:

kql
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4625
| project TimeGenerated, Computer, TargetUserName, IpAddress, Activity
| order by TimeGenerated desc


To inspect security audit-log clearing:

kql
SecurityEvent
| where TimeGenerated > ago(7d)
| where EventID == 1102
| project TimeGenerated, Computer, SubjectUserName, Activity
| order by TimeGenerated desc



The uploaded screenshots include query evidence for Event ID `4625` and Event ID `1102`.

## 6\. Detection scenarios

### 6.1 Brute-force pattern – repeated failed logons

Windows Security Event ID `4625` represents a failed logon. Repeated failures against one or more accounts from a common source can indicate password guessing or brute-force activity.

The supplied evidence includes failed-logon query results, counts grouped by target account, and an incident titled **RDP Brute Force Detection**. The reusable KQL is in `KQL/01-rdp-brute-force-detection.kql`.

### 6.2 Privilege-related activity

The supplied evidence includes an incident labelled **Privilage Escalation**. The screenshot establishes that an incident with this label was present in the lab evidence; it does not reveal the complete detection query or exact event that triggered it.

The repository provides Event ID `4672` as a documented starting point for reviewing special privileges assigned to a logon. This event can be generated by legitimate administrative activity and requires contextual investigation. See `KQL/02-privilege-escalation-special-privileges.kql`.

### 6.3 Defence evasion – security audit log cleared

Windows Security Event ID `1102` indicates that the Security audit log was cleared. This may indicate an attempt to remove evidence, and should be investigated with account, host, and change-management context.

The supplied evidence includes a KQL query filtering Event ID `1102` and an incident labelled **Defence Evasion - Windows Security Log cleared**. See `KQL/03-defence-evasion-security-log-cleared.kql`.

## 7\. Analytics rules

The KQL files are designed to be used as the query logic for scheduled analytics rules. Configure rule name, severity, schedule, lookback, entity mapping, alert details, and incident creation in the Sentinel Analytics interface.

Detailed portal instructions and suggested values are documented in [ANALYTICS-RULES.md](ANALYTICS-RULES.md).

## 8\. Workbook and incident review

The evidence includes a query summarising incident counts by severity from the `SecurityIncident` table, together with chart output. Other screenshots show failed-logon counts and event visualisations.

Workbooks provide a high-level view of event trends and incident distribution. Incident records provide investigation context, severity, status, alerts, and related entities where available.

## 9\. Results and evidence boundaries

The uploaded screenshots support the following statements:

* Azure resources and a Log Analytics workspace were configured.
* Microsoft Sentinel was enabled on the workspace.
* Azure Arc / Azure Monitor Agent onboarding and data-collection configuration were documented.
* Security Event ID `4625` and Event ID `1102` were queried.
* Screenshots show brute-force, privilege-escalation, and defence-evasion incident records.
* Workbook query and chart evidence is present.

The archive does not include exported analytics-rule JSON, a complete set of saved rule definitions, or a separate KQL source file from the original workspace. Therefore, this repository documents reproducible rule templates and setup guidance rather than claiming that every included template exactly matches a rule deployed in the original tenant.

## 10\. Security and publication considerations

* Use a dedicated lab tenant and test endpoint.
* Do not run attack simulations against systems without explicit authorisation.
* Do not commit credentials, tokens, tenant IDs, subscription IDs, private customer data, or unredacted logs.
* Review screenshots before public release; the provided copies have selected browser and portal identity areas blurred, but manual review is still required.
* Remove any evidence that reveals personal information or environment-specific secrets.

## 11\. Conclusion

This lab demonstrates a practical SIEM workflow using Microsoft Sentinel: endpoint onboarding, log collection, KQL-based event investigation, incident review, and workbook visualisation. It provides a foundation for further development of scheduled analytics rules, entity mapping, alert tuning, and incident-response procedures.

