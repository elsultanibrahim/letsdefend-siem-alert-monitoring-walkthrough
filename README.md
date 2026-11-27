# SIEM Alert Monitoring & Triage Walkthrough (LetsDefend)

Practical lab notes covering how a SOC analyst monitors incoming alerts in a SIEM dashboard, filters events, takes ownership of an alert, follows an investigation playbook, and closes the case with clear notes.

## Lab Overview
- **Platform:** LetsDefend (SOC Simulation Environment)
- **Focus Area:** SIEM Monitoring, Alert Triage, Ownership, Playbook Execution, and Alert Closure
- **Goal:** Build a clear, repeatable workflow for handling security alerts from detection to resolution.

## 1. Monitoring Dashboard & Alert Filtering
- Open the **Monitoring** page to view incoming alerts in the **Main Channel** (showing severity, timestamp, rule name, event ID, alert type, and action controls).
- Use the **Filter** button to narrow down alerts by **Severity**, **Role**, **Alert Type**, **Difficulty**, **Date Range**, or **MITRE ATT&CK Techniques**.
- Expand an alert row to inspect key investigation details such as `EventID`, `Event Time`, `Rule`, `Alert Type`, `MITRE ATT&CK` tags, `User`, `FileHash`, and `Hostname`.

## 2. Taking Alert Ownership
- Select an alert to investigate and click the **Take Ownership** action button.
- Confirm the action to move the alert into the **Investigation Channel** so teammates know you are actively handling it and avoid duplicate work.

## 3. Case Creation & Playbook Investigation
- Start a case for the alert and launch the guided **Playbook** to follow structured response steps.
- For phishing-related alerts (such as `EventID: 257` — *SOC282 - Phishing Alert - Deceptive Mail Detected*), gather core email details before diving deeper:
  - When the email was sent
  - SMTP address, sender address, and recipient address
  - Whether the message content looks suspicious
  - Whether there are any attachments

## 4. Closing the Alert
- Return to the **Investigation Channel** once investigation steps are complete.
- Select **Close Alert**, classify the outcome as **True Positive** or **False Positive**, write a clear summary note explaining the finding, and submit to close the alert.

## Disclaimer
This documentation is for educational and lab practice purposes in a simulated training environment.