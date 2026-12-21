# Screenshot Evidence Index

The evidence below is grouped by the stage of the lab. Screenshot copies have selected browser chrome and upper-right portal identity areas blurred. Review every image before publishing to a public repository.

## Setup and data collection

|File|Evidence|
|-|-|
|setup/01-create-resource-group.png|Azure resource group creation|
|setup/02-resource-group-overview.png|Resource group overview|
|setup/03-log-analytics-workspace.png|Log Analytics workspace|
|setup/04-enable-microsoft-sentinel.png|Adding Microsoft Sentinel|
|setup/05-azure-arc-onboarding.png|Azure Arc onboarding workflow|
|setup/06-azure-arc-agent-installation.png|Azure Arc agent installation|
|setup/07-azure-arc-connected.png|Connected Azure Arc machine|
|setup/08-azure-monitor-agent-installation.png|Azure Monitor Agent installation|
|setup/09-azure-monitor-agent-installed.png|Agent installation completion|
|setup/10-windows-security-events-connector.png|Windows Security Events connector|
|setup/11-content-hub.png|Content hub|
|setup/12-data-collection-rule-configuration.png|Data Collection Rule configuration|
|setup/13-data-collection-rule-validation.png|Data Collection Rule validation|
|setup/14-data-source-configuration.png|Data source configuration|
|setup/15-data-source-edit.png|Data source edit view|
|setup/16-windows-system-information.png|Windows system information|
|setup/17-whoami-rule-editor.png|Rule/editor screenshot included in source archive|

## Detection and investigation

|File|Evidence|
|-|-|
|detections/01-security-log-cleared-event-1102.png|KQL query for Windows Event ID 1102|
|detections/02-defence-evasion-incident.png|Defence-evasion incident listing|
|detections/03-privilege-escalation-incident.png|Privilege-escalation incident detail|
|detections/04-failed-logon-event-4625.png|Failed-logon query results|
|detections/05-authentication-events-query.png|Authentication event query|
|detections/06-rdp-brute-force-incident.png|RDP brute-force incident detail|
|detections/07-failed-logons-by-account-query.png|Failed-logon aggregation by account|
|detections/08-privilege-related-query.png|Privilege-related query screenshot|

## Workbooks and visualisations

|File|Evidence|
|-|-|
|workbooks/01-incident-severity-query.png|Incident count query grouped by severity|
|workbooks/02-incident-severity-chart.png|Incident severity chart|
|workbooks/03-failed-logons-chart.png|Failed-logon chart|
|workbooks/04-security-event-summary.png|Security event summary|
|workbooks/05-event-visualization.png|Event visualisation|

## Interpretation notes

* Incident titles in screenshots are reproduced as evidence labels, including spelling as shown in the portal.
* The privilege-escalation screenshot does not show the full analytics-rule logic. The corresponding Event ID `4672` KQL in this repository is a recommended starting query, not a confirmed reconstruction of that incident's trigger.
* Screenshots of queries or incidents do not, by themselves, prove that a scheduled analytics rule was saved and enabled.

