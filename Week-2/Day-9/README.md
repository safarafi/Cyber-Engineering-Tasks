Day 9: Sigma Detection Rules

This folder holds three Sigma rules I wrote from scratch and converted to Splunk SPL with sigma-cli. Sigma is a vendor-neutral YAML format for detection rules, so the same rule can be turned into queries for different SIEMs.

Author: Safa Muhamed Rafi. All rules have status test.

The rules

win_defender_realtime_protection_disabled.yml detects Windows Defender real-time protection being turned off (Event ID 5001). Attackers often disable Defender before running their payloads. It maps to MITRE T1562.001 and has level high.

posh_ps_encoded_command_scriptblock.yml detects PowerShell script block logs (Event ID 4104) that contain -EncodedCommand or its short forms. Encoded commands are a common way to hide malicious code. It maps to MITRE T1059.001 and has level medium.

win_new_local_admin_account.yml detects a local user being created (Event ID 4720) or added to the local Administrators group (Event ID 4732). This is a common persistence technique. It maps to MITRE T1136.001 and has level high.

The converted Splunk queries are saved in splunk_queries.txt.
