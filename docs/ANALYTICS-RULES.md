# Microsoft Sentinel – Analytics Rule Configuration

This guide documents how to convert the included KQL detections into scheduled analytics rules. Menu labels can change as Microsoft updates the portal.

## Before creating rules

1. Open the Microsoft Sentinel workspace.
2. Select **Logs** and confirm that Windows Security Events are arriving in the `SecurityEvent` table.
3. Run each query from the `KQL/` folder manually.
4. Confirm that the event IDs and columns are populated in your workspace.
5. Choose a lookback period and threshold appropriate for the lab. The example values are starting points, not universal production thresholds.

## Create a scheduled analytics rule

1. Open **Microsoft Sentinel → Analytics**.
2. Select **Create → Scheduled query rule**.
3. In **General**, provide a descriptive rule name, severity, status, and MITRE ATT\&CK tactics/techniques where appropriate.
4. In **Set rule logic**, paste the corresponding KQL query.
5. Configure the query scheduling period and query frequency. Ensure the frequency does not exceed the lookback period.
6. Configure alert threshold settings if the query does not already enforce the threshold.
7. Configure entity mapping when the query returns suitable entities (for example, Account, Host, or IP address).
8. Configure alert details and incident creation. Enable incident creation if you want alerts grouped into Sentinel incidents.
9. Review the rule and select **Create**.
10. Reopen the rule and verify that it is enabled.

## Rule 1 – Repeated failed logons / brute-force pattern

**Suggested name:** `Windows - Repeated Failed Logons`

* **Data source:** `SecurityEvent`
* **Event ID:** `4625` (failed logon)
* **Suggested severity:** Medium; raise according to environment and validated threshold.
* **Suggested tactic:** Credential Access
* **KQL:** `KQL/01-rdp-brute-force-detection.kql`

The query groups failed logons by source IP and five-minute time bucket, then filters groups at or above the example threshold of five. Validate the source IP and account fields in your own data. A high count is suspicious, but can also result from mistyped passwords, stale services, or legitimate testing.

**Suggested entity mapping**

* IP entity → `SourceIP`
* Account entity → `TargetAccounts` is a set; for entity mapping, consider modifying the query to return one account per row.
* Host entity → `Hosts` is a set; map a scalar host field if needed.

## Rule 2 – Special privileges assigned to a logon

**Suggested name:** `Windows - Special Privileges Assigned`

* **Data source:** `SecurityEvent`
* **Event ID:** `4672`
* **Suggested severity:** Informational or Low initially; tune after baselining.
* **Suggested tactic:** Privilege Escalation (only where the observed activity and investigation support this classification)
* **KQL:** `KQL/02-privilege-escalation-special-privileges.kql`

Event ID `4672` records special privileges assigned to a new logon. It is not, by itself, proof of malicious privilege escalation. Baseline expected service and administrator accounts, then consider allowlists, unusual logon context, host criticality, and correlation with account/group changes.

**Important evidence note:** The uploaded evidence includes a privilege-escalation incident screenshot. The screenshot does not expose the complete underlying rule query or establish that Event ID `4672` was the exact trigger. The included `4672` query is therefore documented as a detection starting point, not a reconstruction of an unseen rule.

## Rule 3 – Windows Security audit log cleared

**Suggested name:** `Windows - Security Log Cleared`

* **Data source:** `SecurityEvent`
* **Event ID:** `1102`
* **Suggested severity:** High
* **Suggested tactic:** Defense Evasion
* **KQL:** `KQL/03-defence-evasion-security-log-cleared.kql`

Event ID `1102` indicates that the Windows Security audit log was cleared. This can be a sign of defence evasion, although authorised administrative activity must also be considered. The uploaded lab screenshot shows a query filtering `SecurityEvent` for Event ID `1102`, and the incident evidence labels the activity as defence evasion.

## Validation checklist

* Windows endpoint is connected and reporting.
* `SecurityEvent` contains recent records.
* Each query returns expected columns and representative rows.
* Analytics rule is saved and enabled.
* Rule schedule and lookback period are appropriate.
* Entity mapping uses scalar fields with valid values.
* Incident creation is enabled where required.
* Controlled test event produces an alert/incident.
* Incident title, severity, entities, and timestamps are reviewed.
* False positives and expected administrative activity are documented.

## Troubleshooting

* **No rows:** Check AMA health, DCR association, Windows Security event collection, workspace selection, time range, and table availability.
* **Unknown column:** Inspect `SecurityEvent | getschema` or sample rows, then update the query to match your workspace schema.
* **No incident:** Confirm the rule is enabled, the schedule has elapsed, the query returns rows within the lookback, and incident creation is enabled.
* **Too many alerts:** Increase the threshold, add account/host exclusions, or correlate multiple event types. Document every exclusion.

