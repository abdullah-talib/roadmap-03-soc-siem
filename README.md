# Stage 3: SOC Analysis and SIEM

Part of the [Blue Team Roadmap](https://github.com/abdullah-talib/blue-team-roadmap). Previous: [Networking and Linux](https://github.com/abdullah-talib/roadmap-02-networking-linux) · Next: [DFIR](https://github.com/abdullah-talib/roadmap-04-dfir)

**Goal:** work like a junior SOC analyst: triage alerts in a SIEM, investigate them with logs, map them to MITRE ATT&CK, write detections and document what you found. This is the stage that most directly matches SOC job ads in Germany.

**Time:** 8 to 10 weeks at about 10 hours a week.

## What to learn

- [ ] What a SOC does: alert triage, escalation tiers (L1, L2, L3), SLAs, shift handover
- [ ] Windows event logs: 4624, 4625, 4688, 4720, 7045, and what each one means
- [ ] Sysmon: process creation (event 1), network connections (3), file creation (11)
- [ ] SIEM basics: ingestion, parsing, fields, searches, dashboards, alerts
- [ ] Splunk SPL and Microsoft Sentinel KQL: the two query languages German job ads ask for most
- [ ] EDR concepts: what Microsoft Defender for Endpoint or CrowdStrike show you
- [ ] MITRE ATT&CK in practice: mapping an alert to a technique
- [ ] Detection engineering: writing rules in Sigma, testing, tuning false positives
- [ ] Phishing analysis: headers, URLs, attachments, sandboxes
- [ ] Threat intelligence basics: indicators of compromise, MISP
- [ ] Writing a clear incident ticket

## Free resources

| Resource | Type | Why |
|---|---|---|
| [Splunk free training](https://www.splunk.com/en_us/training.html) | Courses | Dozens of free self-paced courses; start with the introductory search courses |
| [Splunk Boss of the SOC v3 dataset](https://github.com/splunk/botsv3) | Practice data | Real attack data to investigate in your own Splunk |
| [Microsoft Learn: SC-200 path](https://learn.microsoft.com/en-us/credentials/certifications/security-operations-analyst/) | Course | Free training for Sentinel, Defender and KQL |
| [Wazuh documentation](https://documentation.wazuh.com) | Docs | Free, open-source SIEM/XDR you can run at home |
| [Sigma](https://sigmahq.io) and [SigmaHQ rules](https://github.com/SigmaHQ/sigma) | Docs and rules | Vendor-neutral detection rules that convert to SPL and KQL |
| [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | Attack simulation | Small, safe tests mapped to ATT&CK to check your detections |
| [TryHackMe: SOC Level 1 path](https://tryhackme.com) | Labs | Guided SOC analyst training |
| [LetsDefend](https://letsdefend.io) | SOC simulator | Practise alert triage in a realistic SOC interface |
| [Blue Team Labs Online](https://blueteamlabs.online) | Challenges | Free investigation challenges |
| [CyberDefenders](https://cyberdefenders.org) | Challenges | Blue team labs with real artefacts |

## Hands-on labs

1. Install the free Splunk trial or Wazuh, ingest Windows logs from a VM with Sysmon, and build a dashboard of failed logins.
2. Investigate the Boss of the SOC v3 dataset and answer at least 10 of its questions.
3. Run three Atomic Red Team tests on your lab VM, find each one in your SIEM and map it to ATT&CK.
4. Write two Sigma rules for the tests you ran, convert them to SPL with `sigma-cli`, and confirm they fire.
5. Complete 20 alerts in LetsDefend and keep notes on your reasoning for each.

## Portfolio project

Build a **home detection lab** and publish it: architecture diagram, setup steps, the attacks you simulated, the detections you wrote and screenshots of them firing. See [detection-lab](https://github.com/abdullah-talib/detection-lab) and [sigma-rules](https://github.com/abdullah-talib/sigma-rules) for examples.

## Done when

- [ ] You can triage an alert and decide in 10 minutes whether to close or escalate it, with written reasons
- [ ] You can write a working search in both SPL and KQL for failed logins followed by a success
- [ ] You have at least three tested Sigma rules on GitHub

## License

[MIT](LICENSE)
