# Detection Rules

Microsoft Sentinel KQL detection rules for follow-on activity after the Nov 2026 Entra Connect Health breach.

All rules focus on what customers CAN see in their own telemetry: suspicious sign-ins, phishing, mailbox-rule changes, and privilege escalation targeting admin accounts whose emails were exposed.

## Rule index

| # | File | Rule | Data source | MITRE technique |
|---|------|------|-------------|-----------------|
| 01 | [rule-01-new-country-signin-admin.kql](./rule-01-new-country-signin-admin.kql) | New-country sign-in on admin accounts | SigninLogs | T1078 |
| 02 | [rule-02-impossible-travel-admin.kql](./rule-02-impossible-travel-admin.kql) | Impossible travel on admin accounts | SigninLogs | T1078.004 |
| 03 | [rule-03-legacy-auth-admin.kql](./rule-03-legacy-auth-admin.kql) | Legacy authentication attempts on admin accounts | SigninLogs | T1110, T1078.004 |
| 04 | [rule-04-microsoft-impersonation-phish-admin.kql](./rule-04-microsoft-impersonation-phish-admin.kql) | Microsoft-impersonation phishing targeting admins | EmailEvents | T1566.002 |
| 05 | [rule-05-admin-mailbox-rule-change.kql](./rule-05-admin-mailbox-rule-change.kql) | Mailbox rule or forwarding change on admin accounts | OfficeActivity | T1114.003, T1137.005 |
| 06 | [rule-06-privileged-role-assignment.kql](./rule-06-privileged-role-assignment.kql) | Privileged role assignment | AuditLogs | T1098.003, T1078.004 |

## How to deploy

1. Open any rule file.
2. Replace the `AdminAccounts` list at the top with your organization's privileged UPNs. (In production, replace with a Sentinel watchlist.)
3. Read the tuning guidance in the header comment.
4. Paste the query into the Sentinel Logs workspace and run as a hunt first.
5. Review results against your known-good baseline, then convert to an analytics rule with the severity suggested in the comments.

## Data source requirements

| Data source | Needed for rules | Requires |
|-------------|------------------|----------|
| SigninLogs | 01, 02, 03 | Microsoft Entra ID (included in M365 business tiers) |
| EmailEvents | 04 | Microsoft Defender for Office 365 Plan 2 or M365 E5 Security |
| OfficeActivity | 05 | Microsoft 365 Unified Audit Log (default-on for most tiers) |
| AuditLogs | 06 | Microsoft Entra ID directory audit logs (default-on) |

## Testing status

All rules are syntactically validated against Microsoft KQL reference documentation. They have not been run against a production Sentinel tenant. Treat them as curated starting points, not plug-and-play analytics rules. Tune before alerting.
