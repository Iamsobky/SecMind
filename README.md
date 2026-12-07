# SecMind — AI-Augmented SOC on Wazuh

**Graduation Project — Digital Egypt Pioneers Initiative (DEPI)**  
**Track:** Cyber Security Incident Response Analyst · **Group:** `GHR5_ISS2_S1_Odd`  
**Supervisor:** Eng. Shehab Elbatal

SecMind is an AI-augmented mini SOC (Blue Team) built on **Wazuh SIEM**, enhanced with a **Google Gemini** triage layer that analyzes high-severity alerts (`Level >= 10`), correlates related events, maps them to MITRE ATT&CK, and delivers plain-language explanations and remediation guidance to the Wazuh Dashboard and Telegram.

> **Core Design Principle — AI advises. Rules act.**  
> Wazuh rules and Active Response handle detection and automated containment; the AI layer only explains, correlates, and recommends.

## Repository Contents

- `integrations/custom-ai-triage`: Python integration script for Wazuh Manager (Gemini LLM analysis, incident correlation, retry/fallback logic, rate control, and Telegram alerting).
- `rules/local_rules.xml`: Custom Wazuh detection and alert rules (malicious file detection, SQL Injection behavior matching, and AI triage trigger rules).

## Supported Detection & Response Scenarios

- **Malicious File Detection (VirusTotal):** Hash lookup on file changes with automatic malware removal (`remove-threat`).
- **Malicious IP Detection (AlienVault OTX):** CDB blocklist matching with timed firewall blocking (`firewall-drop`).
- **SSH Brute Force:** Failed-login threshold detection with automatic IP blocking.
- **SQL Injection:** Custom behavior-based Wazuh rule matching web attack payloads.

## Security Note

All API keys and tokens are read from separate files stored outside the repository (`.ai_key`, `.tg_token`, `.tg_chat_id` under `/var/ossec/integrations/`) and are excluded via `.gitignore`. No secrets or credentials are committed to this repository.

## Team Members

- **Omar Akram El-Sobky** (Team Leader)
- **Omar Abdelaziem Soliman**
- **Yasmin Nazih**
- **Radwa Hassan**
- **Ahmad Mohamed**
- **Salma Ahmed**
