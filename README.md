# Entra Connect Health Breach: Detection Rules

Reconstruction and detection logic for the **Microsoft Entra Connect Health API breach** disclosed on November 20, 2026.

This repo contains:
- A full research reconstruction of the breach based on public sources
- A 6-rule Microsoft Sentinel KQL detection pack focused on post-breach follow-on attacks
- An attack-flow walkthrough mapped to MITRE ATT&CK

## Why this repo exists

Microsoft disclosed on November 20, 2026 that an API vulnerability in the Entra Connect Health service had allowed unauthorized read-only access to tenant metadata for 109 days before detection. The exposed data included administrator and technical-contact email addresses, tenant IDs, license tiers, and directory sync status.

No CVE was assigned, no MSRC advisory was published, and the technical mechanism was not disclosed. Microsoft handled remediation server-side.

Because the vulnerable API lived at Microsoft, customers cannot retroactively detect the original exposure. But the leaked admin contact data is now a high-quality targeting list for follow-on phishing and account takeover. This repo focuses on detecting that follow-on activity in customer-owned telemetry.

## Repo structure

```
entra-connect-health-detection/
├── detections/            Microsoft Sentinel KQL rules
│   ├── rule-01-new-country-signin-admin.kql
│   ├── rule-02-impossible-travel-admin.kql
│   ├── rule-03-legacy-auth-admin.kql
│   ├── rule-04-microsoft-impersonation-phish-admin.kql
│   ├── rule-05-admin-mailbox-rule-change.kql
│   └── rule-06-privileged-role-assignment.kql
├── docs/                  Attack flow reconstruction
│   └── attack-flow.md
├── sources/               Research notes with every claim tied to a source
│   └── research-notes.md
├── LICENSE
└── README.md
```

## The 6 detection rules at a glance

| # | Rule | Data source | MITRE technique |
|---|------|-------------|-----------------|
| 01 | New-country sign-in for admin accounts | SigninLogs | T1078 |
| 02 | Impossible travel for admin accounts | SigninLogs | T1078.004 |
| 03 | Legacy authentication attempts on admin accounts | SigninLogs | T1110, T1078.004 |
| 04 | Microsoft-impersonation phishing targeting admins | EmailEvents | T1566.002 |
| 05 | Mailbox rule or forwarding change on admin accounts | OfficeActivity | T1114.003, T1137.005 |
| 06 | Privileged role assignment | AuditLogs | T1098.003, T1078.004 |

Each file includes context, tuning guidance, expected false positives, and inline comments explaining the KQL.

## How to use the rules

1. Open the rule file in the `detections/` folder.
2. Replace the `AdminAccounts` list at the top with your organization's actual privileged UPNs.
3. Review the tuning guidance in the header comment.
4. Paste into Microsoft Sentinel Logs, run as a hunt query first, and review results against your known-good baseline before converting to an alert rule.

## Limitations

- Rules are syntactically validated against Microsoft's KQL reference and the Sentinel data-schema documentation. They have not been run against a production tenant.
- Rule 04 (phishing) requires Microsoft Defender for Office 365 Plan 2 or Microsoft 365 E5 Security.
- Rule 05 (mailbox rules) requires Exchange audit logging enabled.
- `AdminAccounts` is hardcoded for clarity. In production, replace with a Sentinel watchlist that pulls from IdentityInfo or a HR system.

## Sources

Full source list with URLs is in `sources/research-notes.md`. Primary sources used:

1. Microsoft's notification email to affected admins (November 20, 2026, reproduced in Source 2)
2. BleepingComputer: ["Microsoft Entra Connect Health flaw exploited to steal tenant data"](https://www.bleepingcomputer.com/news/security/microsoft-entra-connect-health-flaw-exploited-to-steal-tenant-data/)
3. Aviatrix Threat Research Center: [write-up](https://aviatrix.ai/threat-research-center/microsoft-entra-connect-health-flaw-exploited-to-steal-tenant-data/)
4. Microsoft AzureAD GitHub: [EntraIDGovernance / ConnectHealth](https://github.com/AzureAD/EntraIDGovernance/tree/main/ConnectHealth) (official Microsoft scripts referenced in the breach notification)

## Author

Astha Patel
[LinkedIn](https://linkedin.com/in/asthap23) | [GitHub](https://github.com/astha2310) | [Portfolio](https://asthaos.vercel.app/)

## License

MIT. See `LICENSE`.
