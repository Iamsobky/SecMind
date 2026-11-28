# SOC AI Triage Lab

A mini SOC (Blue Team) lab on AWS built on Wazuh, with an AI layer (Gemini) that analyzes high-severity alerts and explains them in plain language, then sends the results to Telegram.

## Contents

- `integrations/custom-ai-triage`: Gemini integration script for Wazuh (analysis, event correlation, retry logic).
- `rules/local_rules.xml`: Custom Wazuh rules (malicious file detection, SQL Injection, AI triage integration).

## Security Note

The script reads API keys and tokens from separate files kept outside this repository (`.ai_key`, `.tg_token`, `.tg_chat_id`). No secrets are stored in this repo.

## Supported Scenarios

- Malicious file detection (VirusTotal) with automatic removal.
- Malicious IP detection (AlienVault) with automatic blocking.
- SSH brute force detection with automatic blocking.
- SQL Injection detection using a custom rule.

Every alert with severity level 10 or higher is analyzed by the AI and shown in the Wazuh Dashboard and on Telegram. The AI only explains and recommends; it never blocks or deletes anything on its own.
