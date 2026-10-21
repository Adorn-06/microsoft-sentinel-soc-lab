# 🛡️ Microsoft Sentinel SOC Lab

A hands-on **Security Operations Center (SOC) lab** built using **Microsoft Sentinel in a Windows environment** to practice SIEM-based security monitoring, KQL detection engineering, automated threat identification, alert investigation, and MITRE ATT&CK mapping.

The project focuses on developing and testing individual scheduled analytics rules to identify suspicious activity associated with remote brute-force attempts, privilege escalation attempts, defense-evasion commands, and discovery command execution.

---

## 📌 Project Overview

This project demonstrates how Microsoft Sentinel can be configured to collect Windows security telemetry, analyze events using **Kusto Query Language (KQL)**, and automatically identify activity matching defined detection conditions through scheduled analytics rules.

The monitoring structure was developed around four security scenarios:

1. **Remote Brute-Force Attack Monitoring** — identifying suspicious remote authentication failures.
2. **Privilege Escalation Attempt Monitoring** — identifying activity associated with potential privilege escalation.
3. **Defense-Evasion Command Identification** — detecting command execution associated with defense-evasion testing.
4. **Discovery Command Execution Monitoring** — identifying command execution associated with system or environment discovery.

Each scenario uses its own KQL detection logic and scheduled analytics rule. The rules evaluate collected security telemetry against their configured conditions to identify matching activity and support subsequent alert investigation.

The lab was developed as a practical learning environment for understanding SIEM data collection, detection engineering, automated security monitoring, and SOC investigation workflows.

---

## 🎯 Project Objectives

- Configure Microsoft Sentinel for security monitoring in Azure.
- Connect a Windows environment to the monitoring infrastructure.
- Collect Windows security telemetry for investigation.
- Develop separate KQL detection queries for four security scenarios.
- Configure and test scheduled analytics rules.
- Automatically identify activity matching defined detection conditions.
- Investigate security events and review resulting alerts or incidents where generated.
- Understand how detection logic supports SOC monitoring and incident investigation.
- Relate observed activity to the MITRE ATT&CK framework where supported by evidence.
- Document the monitoring architecture, detection logic, and investigation process.

---

## 🖥️ Lab Environment

| Component | Implementation |
|---|---|
| SIEM Platform | Microsoft Sentinel |
| Cloud Platform | Microsoft Azure |
| Monitored Environment | Windows |
| Log Storage and Querying | Azure Log Analytics workspace |
| Endpoint Connectivity | Azure Arc |
| Monitoring Agent | Azure Monitor Agent |
| Data Collection | Data connector and Data Collection Rule |
| Query Language | Kusto Query Language (KQL) |
| Detection Method | Scheduled analytics rules |
| Security Telemetry | Windows security events and process-related events, as configured |
| Detection Scenarios | Remote brute force, privilege escalation, defense evasion, and discovery |
| Framework | MITRE ATT&CK |

---

## 🏗️ Lab Architecture

The monitoring infrastructure follows the collection, ingestion, detection, and investigation workflow below.

```text
┌──────────────────────────────────┐
│         Windows Endpoint         │
│                                  │
│  Windows Security Events         │
│  Authentication Activity         │
│  Process / Command Execution     │
└─────────────────┬────────────────┘
                  │
                  ▼
┌──────────────────────────────────┐
│          Azure Arc               │
│                                  │
│  Windows Machine Connectivity    │
└─────────────────┬────────────────┘
                  │
                  ▼
┌──────────────────────────────────┐
│       Azure Monitor Agent        │
│                                  │
│      Endpoint Data Collection    │
└─────────────────┬────────────────┘
                  │
                  ▼
┌──────────────────────────────────┐
│     Data Collection Rule (DCR)   │
│                                  │
│  Configured Event Collection     │
└─────────────────┬────────────────┘
                  │
                  ▼
┌──────────────────────────────────┐
│      Log Analytics Workspace     │
│                                  │
│     Security Telemetry Storage   │
│        and KQL Queries           │
└─────────────────┬────────────────┘
                  │
                  ▼
┌──────────────────────────────────┐
│       Microsoft Sentinel         │
│                                  │
│  Individual KQL Detection Rules  │
│  Scheduled Analytics Rules       │
│  Alerts and Incidents, if raised │
└─────────────────┬────────────────┘
                  │
                  ▼
┌──────────────────────────────────┐
│        SOC Investigation         │
│                                  │
│  Review → Validate → Analyze     │
│  Document Findings               │
└─────────────────┬────────────────┘
                  │
                  ▼
┌──────────────────────────────────┐
│       MITRE ATT&CK Mapping       │
│                                  │
│  Evidence-Based Technique Mapping│
└──────────────────────────────────┘
```

### Monitoring Infrastructure Setup

The environment was configured through the following sequence:

1. Created an Azure resource group.
2. Created a Log Analytics workspace.
3. Added Microsoft Sentinel to the workspace.
4. Configured the relevant data connector.
5. Connected the Windows machine through Azure Arc.
6. Configured the Azure Monitor Agent Windows extension.
7. Used the Windows Security Events content available through the Microsoft Sentinel Content Hub.
8. Configured a Data Collection Rule to collect the required Windows security telemetry.
9. Developed KQL detection queries for the four monitoring scenarios.
10. Created and tested separate scheduled analytics rules for the corresponding detection scenarios.

**Architecture diagram:** [`architecture/sentinel-lab-architecture.png`](architecture/sentinel-lab-architecture.png)

---

## 🔎 Security Monitoring and Detection Scenarios

The main component of this project is a set of individual KQL-based scheduled analytics rules designed to identify activity associated with four security scenarios.

### 1. Remote Brute-Force Attack Monitoring

**Objective:** Identify suspicious remote authentication activity that may indicate a brute-force attempt.

The detection logic analyzes relevant authentication events to identify patterns matching the configured detection conditions.

Monitoring considerations include:

- Failed authentication activity.
- Account associated with the event.
- Event timestamp.
- Target computer or host.
- Logon type.
- Source information, where available in the collected telemetry.
- Repeated authentication failures matching the detection logic.

**Implementation:** A dedicated KQL query and scheduled analytics rule were configured for remote brute-force monitoring.

**Relevant Windows event:** Event ID 4625, where applicable to the collected authentication telemetry and query.

**Evidence:** See the relevant detection query, analytics rule documentation, and screenshots in the repository.

### 2. Privilege Escalation Attempt Monitoring

**Objective:** Identify activity associated with potential privilege escalation within the monitored Windows environment.

The detection logic evaluates the relevant collected security events against conditions defined in the corresponding KQL query.

Investigation considerations include:

- Account associated with the activity.
- Timestamp and affected host.
- Relevant security event details.
- Group membership or privilege-related activity, where collected and covered by the rule.
- Whether the observed activity matches the intended detection condition.

**Implementation:** A dedicated KQL query and scheduled analytics rule were configured to identify activity associated with privilege escalation attempts.

**Investigation approach:** Review matching events and supporting evidence before determining whether the activity represents suspicious behavior.

### 3. Defense-Evasion Command Identification

**Objective:** Identify command execution associated with defense-evasion testing in the lab.

The detection logic searches the relevant process or command-execution telemetry for activity matching the configured KQL conditions.

Monitoring considerations include:

- Executed process or command information.
- Command-line details, where available.
- Executing account.
- Host and timestamp.
- Context surrounding the detected execution.
- Whether the activity matches the expected defense-evasion detection criteria.

**Implementation:** A dedicated KQL query and scheduled analytics rule were configured to identify the selected defense-evasion command activity.

The detection is based on the telemetry and conditions configured in the rule; a matching command does not, by itself, establish that a system has been compromised.

### 4. Discovery Command Execution Monitoring

**Objective:** Identify command execution associated with system or environment discovery.

The detection logic analyzes relevant process or command-execution telemetry for commands matching the configured detection conditions.

Investigation considerations include:

- Process or command name.
- Command-line information, where collected.
- Executing account.
- Host and timestamp.
- Relevant execution context.
- Whether the command matches the discovery activity covered by the rule.

**Implementation:** A dedicated KQL query and scheduled analytics rule were configured to identify the selected discovery command activity.

The resulting matches can be reviewed to understand the activity and determine whether additional investigation is warranted.

---

## ⚙️ KQL Detection Engineering

Kusto Query Language (KQL) was used to develop the detection logic for the four monitoring scenarios.

Each detection scenario has its own query so that the monitoring conditions can be maintained, tested, and documented separately.

| Detection scenario | KQL detection purpose |
|---|---|
| Remote brute force | Identify authentication activity matching configured brute-force conditions |
| Privilege escalation | Identify relevant events associated with potential privilege escalation |
| Defense evasion | Identify selected commands associated with defense-evasion activity |
| Discovery | Identify selected commands associated with discovery activity |

### Detection Workflow

```text
Windows Security Telemetry
           │
           ▼
   KQL Detection Query
           │
           ▼
 Scheduled Analytics Rule
           │
           ▼
 Evaluation of Detection Conditions
           │
           ▼
 Matching Activity Identified
           │
           ▼
 Alert / Incident, if generated
           │
           ▼
      SOC Investigation
```

The scheduled analytics rules evaluate the configured query according to their schedule and settings. Detection results and alert or incident creation depend on the query results and the rule configuration.

**Repository location:** See the `kql/` and `analytics-rules/` directories for the detection queries and corresponding rule documentation.

---

## 🚨 Alert and Incident Investigation

The investigation workflow focuses on reviewing activity identified by the detection rules and validating the available evidence.

The process follows these general steps:

1. Identify the matching event or detection result.
2. Review the relevant KQL query and detection condition.
3. Examine the account, host, timestamp, and available event details.
4. Correlate related telemetry where available.
5. Determine whether the observed activity matches the expected test scenario.
6. Document the investigation findings.
7. Map the behavior to MITRE ATT&CK where the evidence supports the mapping.

```text
Detection Result
       ↓
Initial Review
       ↓
Validate Matching Event
       ↓
Inspect Supporting Telemetry
       ↓
Analyze Activity and Context
       ↓
Document Findings
       ↓
MITRE ATT&CK Mapping, Where Applicable
```

A detection match is an investigative starting point, not automatic proof of malicious activity.

---

## 📊 Microsoft Sentinel Workbooks

Microsoft Sentinel workbooks were explored for security monitoring and visualization.

The planned monitoring views included:

- Incidents by severity.
- Failed logons over time.
- Top affected users.
- Security event trends.
- MITRE ATT&CK-related visibility.

Workbook documentation and any available screenshots are maintained separately.

**Workbook documentation:** [`workbooks/workbook-documentation.md`](workbooks/workbook-documentation.md)

Only describe a visualization as implemented if it was actually configured and verified in the lab.

---

## 🧩 MITRE ATT&CK Mapping

The detection scenarios can be related to MITRE ATT&CK techniques when the observed behavior and available evidence support the mapping.

The mapping process considers:

- Observed activity.
- Relevant security telemetry.
- Detection query and rule conditions.
- Behavior represented by the evidence.
- Applicable ATT&CK tactic and technique.

The four monitoring scenarios provide a basis for investigating behaviors associated with brute force, privilege escalation, defense evasion, and discovery.

Exact technique identifiers should be documented in `mitre-mapping/attack-mapping.md` only when the detection logic and observed activity support those mappings.

---

## 📸 Project Evidence

Screenshots and supporting documentation should demonstrate the actual configuration and behavior of the lab.

Recommended evidence includes:

- Microsoft Sentinel workspace and configuration.
- Windows data collection configuration.
- Individual scheduled analytics rules.
- KQL detection queries.
- Detection results for the four monitoring scenarios.
- Related alerts or incidents, where generated.
- Workbook visualizations, where implemented.

Example repository references:

### Sentinel Incidents

![Sentinel Incidents](screenshots/incidents.png)

### Scheduled Analytics Rule

![Scheduled Analytics Rule](screenshots/analytics-rule.png)

### Sentinel Workbook

![Sentinel Workbook](screenshots/workbook.png)

Ensure the filenames match the screenshots committed to the repository. Remove any image references for files that do not exist.

---

## 📁 Repository Structure

The repository can be organized as follows. Keep only the files and directories that actually exist in your GitHub repository.

```text
microsoft-sentinel-soc-lab/
│
├── README.md
│
├── architecture/
│   └── sentinel-lab-architecture.png
│
├── analytics-rules/
│   ├── remote-brute-force-rule.md
│   ├── privilege-escalation-rule.md
│   ├── defense-evasion-rule.md
│   └── discovery-command-rule.md
│
├── kql/
│   ├── remote-brute-force.kql
│   ├── privilege-escalation.kql
│   ├── defense-evasion.kql
│   └── discovery-command.kql
│
├── investigations/
│   ├── remote-brute-force-investigation.md
│   ├── privilege-escalation-investigation.md
│   ├── defense-evasion-investigation.md
│   └── discovery-command-investigation.md
│
├── workbooks/
│   └── workbook-documentation.md
│
├── screenshots/
│   ├── incidents.png
│   ├── analytics-rule.png
│   └── workbook.png
│
└── mitre-mapping/
    └── attack-mapping.md
```

---

## 🧠 Skills Demonstrated

### SIEM and Security Operations

- Microsoft Sentinel configuration.
- SIEM-based security monitoring.
- Security telemetry collection.
- KQL-based investigation.
- Detection engineering.
- Scheduled analytics rule configuration.
- Alert and incident investigation, where generated.
- Security event analysis.

### Detection Scenarios

- Remote brute-force attempt monitoring.
- Privilege escalation attempt monitoring.
- Defense-evasion command identification.
- Discovery command execution monitoring.

### Windows Security

- Windows security telemetry.
- Authentication event analysis.
- Process and command-execution analysis.
- Investigation of relevant security events.

### Azure Monitoring Infrastructure

- Log Analytics workspace.
- Microsoft Sentinel.
- Azure Arc.
- Azure Monitor Agent.
- Data connectors.
- Data Collection Rules.

### Security Framework

- MITRE ATT&CK mapping.
- Evidence-based detection analysis.
- SOC investigation documentation.

---

## 📚 Key Learning Outcomes

Through this project, I developed practical understanding of:

- Configuring a cloud-based SIEM monitoring environment.
- Collecting Windows security telemetry for analysis.
- Developing separate KQL detection queries for different security scenarios.
- Configuring scheduled analytics rules to identify activity matching detection conditions.
- Monitoring authentication, privilege-related, defense-evasion, and discovery activity.
- Reviewing detection results and supporting event evidence.
- Understanding the relationship between detection logic, alerts, incidents, and SOC investigation.
- Relating observed behaviors to MITRE ATT&CK where supported by evidence.
- Documenting detection logic and monitoring architecture.

---

## ⚠️ Lab Disclaimer

This repository documents cybersecurity learning activities performed in a controlled lab environment.

The detection rules were developed for educational purposes to practice SIEM configuration, KQL detection engineering, security monitoring, and SOC investigation.

A detection match does not necessarily indicate a confirmed attack. Results depend on the telemetry collected, the query conditions, and the analytics rule configuration.

---

## 👤 Author

**Adorn Cyriac Mathew**

Cybersecurity Researcher | Entry-Level SOC Analyst

**Focus:** Security Operations • Microsoft Sentinel • SIEM Monitoring • KQL • Threat Detection • Incident Investigation • Blue Team Operations

GitHub: [Adorn-06](https://github.com/Adorn-06)
