# Research Notes: Microsoft Entra Connect Health Breach (Nov 2026)

> Working document. Every claim here must be tied to a source in the Sources section.

## 1. What is Entra Connect Health


- Service purpose: A cloud-based monitoring service that lets administrators monitor the health, performance, and alerts of their on-premises identity infrastructure through the Microsoft Entra admin center. [2]
- Who uses it: Organizations that run hybrid identity, meaning they have on-premises servers (Active Directory, AD FS, Entra Connect Sync) that sync with Microsoft's cloud. Both direct customers and MSPs managing tenants on behalf of other companies. [2]
- What data it handles: Tenant-level metadata including tenant IDs, display names, initial domain names, country codes, Microsoft Entra license tiers, directory sync status and timestamps, Connect Health onboarding status, and administrator and technical contact email addresses. [2]
- Where it sits in the Microsoft stack: It is a Microsoft-hosted cloud service that sits between on-premises identity servers and the Microsoft Entra admin center. Agents installed on customer servers send data up to the Connect Health service. [2]

## 2. Timeline

| Date | Event | Source |
|------|-------|--------|
| 2026-07-23 | Vulnerable code was introduced into the Entra Connect Health API | [2] |
| 2026-11-09 | Microsoft discovered the vulnerability | [2] |
| 2026-11-19 | Microsoft deployed a server-side fix and began reviewing telemetry for unauthorized API calls | [2] |
| 2026-11-20 | Microsoft completed its investigation and began notifying affected organizations through Azure Service Health | [2] |
| 2026-11-21 | BleepingComputer published the first public report after a Microsoft spokesperson confirmed the breach | [2] |

Days undetected (July 23 to November 9): 109 days
Total exposure window (July 23 to November 19 fix): 119 days

## 3. The vulnerability

- Vulnerable component: The Microsoft Entra Connect Health API (the cloud-side API, not the agent installed on customer servers). [2]
- Type of flaw: Not specified publicly by Microsoft. BleepingComputer describes it only as "a vulnerability in the Entra Connect Health API" that allowed unauthorized parties to read tenant metadata. [2]
- API behavior that was abusable: The API returned tenant-level metadata to unauthorized callers. Microsoft has not published the specific endpoint or the authentication logic that failed. [2]
- How Microsoft detected it: Not disclosed publicly. Microsoft only states that the vulnerability was discovered on November 9, 2026. [2]
- CVE assigned: None. Microsoft has not published an MSRC advisory or CVE for this flaw as of early December 2026. [2]

## 4. What was accessed

Confirmed exposed:
- Email addresses of tenant technical contacts and administrator accounts [2]
- Tenant IDs [2]
- Tenant display names [2]
- Initial domain names [2]
- Country codes and regional information [2]
- Microsoft Entra license tiers [2]
- Directory synchronization status (whether sync was enabled and the last sync timestamp) [2]
- Connect Health onboarding status [2]
- An expired certificate previously used to register Connect Health agents with a Microsoft internal service that was decommissioned in late 2024. The certificate was no longer in use but remained in Connect Health storage and was still returned by the API. [2]

Confirmed NOT exposed (per Microsoft):
- User passwords [2]
- Password hashes [2]
- Authentication tokens [2]
- Valid cryptographic keys [2]
- On-premises server and Active Directory topology details [2]
- Azure subscription information [2]
## 5. Who was affected

- Scope: Microsoft has not publicly disclosed how many organizations were impacted. More than a dozen administrators reported receiving the notification on Reddit, but the true total is unknown. [2]
- Customer types: Direct Microsoft Entra customers that use Connect Health, and Managed Service Providers (MSPs) that use Connect Health to monitor identity infrastructure on behalf of their own customers. [2]
- Notification method Microsoft used: Azure Service Health security advisory, delivered to tenant administrators. Some MSPs received notifications for multiple customer tenants, with emails arriving hours apart. [2]
- Pattern worth noting: The MSP notification pattern (one MSP receiving many separate notifications for different customer tenants) suggests either that MSPs were a disproportionate share of affected organizations, or that attackers were enumerating broadly rather than targeting one organization at a time. [2, interpretation]

## 6. Attacker profile

- Attribution: Unknown. Microsoft has not disclosed who exploited the vulnerability. [2]
- Motivation (if stated): Not stated by Microsoft. Based on the data exposed (admin emails, tenant metadata, license tiers), the likely motivation is reconnaissance for follow-on targeted phishing and social engineering, not immediate destructive action. [2, interpretation]
- Observed post-exploit activity: Microsoft stated: "We did not identify any unauthorized configuration changes." This means the attackers only read data; they did not alter settings or create accounts. [2]
- When attacks began: Microsoft has not disclosed when attackers first found and started exploiting the flaw. The flaw existed from July 23 to November 19, so attacks could have started any time in that 119-day window. [2]
## 7. Downstream risk

Why this matters even though no passwords leaked:

- Targeted phishing against admins. The exposed admin and technical contact emails, paired with tenant display names and license tiers, give attackers a precise targeting list. A phishing email can now name the admin personally, name their company, and reference the exact Microsoft services they pay for. That level of personalization bypasses the "this looks generic" instinct that stops most phishing. [2, interpretation]

- MSP cascade risk. MSPs that manage many customer tenants received notifications for multiple tenants. If an attacker compromises one MSP admin account, they can pivot into every customer tenant that MSP manages. [2, interpretation]

- Microsoft's own guidance confirms this risk. Microsoft advised affected organizations to "alert their security teams to potential targeted phishing and social-engineering attacks that could target the exposed administrator email addresses and tenant information" and to "ensure privileged accounts use phishing-resistant multifactor authentication." [2]

- Microsoft's exact words on what did happen: "On 20 November 2026, we concluded our investigation and determined that unauthorized read-only access to tenant-level metadata associated with your organization had occurred. We did not identify any unauthorized configuration changes." [2]

- The quiet-fix angle. Microsoft did not publish an MSRC advisory or CVE for this flaw. Only the notified tenants know. Every other organization (including other Connect Health customers that may have been affected but not flagged) has no public record to investigate against. This limits industry-wide hunting and detection work. [2, interpretation]

## 8. Microsoft's remediation

Server-side fix (what Microsoft did):
- Deployed a server-side fix on November 19, 2026, to prevent further exploitation. [2]
- Reviewed available telemetry to identify unauthorized API calls affecting customers. [2]
- Completed the investigation on November 20 and began notifying affected organizations through Azure Service Health. [2]
- Published a PowerShell script at aka.ms/ConnectHealth/scripts that lets admins view the types of tenant metadata that could have been exposed. The script shows current configuration values, not the data actually accessed during the breach. [2]

Customer-side actions recommended by Microsoft:
- No software updates or other customer remediation are required to address the vulnerability itself. The fix is entirely server-side. [2]
- Alert security teams to potential targeted phishing and social-engineering attacks that could use the exposed administrator email addresses and tenant information. [2]
- Ensure privileged accounts use phishing-resistant multifactor authentication. [2]
- Review Connect Health configurations. [2]
- Examine Microsoft Entra audit and sign-in logs for suspicious activity. [2]

Microsoft's public statement to BleepingComputer:
"We identified and addressed a security issue affecting Microsoft Entra Connect Health that could have resulted in unauthorized access to tenant-level contact and configuration metadata. We deployed a fix on November 19, 2026, and have notified impacted customers through Azure Service Health, providing guidance and support." [2]

Microsoft declined to provide further technical details about the breach. [2]

## 9. MITRE ATT&CK mapping

Based on the public facts, the attacker used these ATT&CK techniques. Only the ones defensible from the known facts are included here; two techniques that Source 3 included but that are not justified by public evidence are excluded and noted at the end.

- T1190 Exploit Public-Facing Application (Initial Access). The attacker reached and abused a publicly accessible cloud API endpoint. [3]
- T1087.004 Account Discovery: Cloud Account (Discovery). The attacker enumerated tenant-level accounts and admin contact emails. [3, matches breach facts]
- T1619 Cloud Storage Object Discovery (Discovery). The attacker enumerated tenant metadata objects returned by the API. [3]
- T1567 Exfiltration Over Web Service (Exfiltration). Data was exfiltrated through the same web-service API used to read it. [3]
- T1598.003 Phishing for Information (Reconnaissance). The exposed data enables future spearphishing campaigns against the identified admins. Mapped here because downstream phishing is the stated risk, not because phishing has been observed. [3, forward-looking]

Excluded with reason:
- T1552.004 Unsecured Credentials: Private Keys. Source 3 listed this, but Microsoft stated no valid cryptographic keys were exposed. The one certificate returned was expired and from a service decommissioned in late 2024. [2]
- T1078.004 Valid Accounts: Cloud Accounts. Source 3 listed this, but no credentials, tokens, or valid accounts were used by the attacker per Microsoft's statement. [2]

Compliance frameworks potentially implicated (per Source 3):
- GDPR Articles 33 and 34 (admin emails are personal data; EU organizations that received the Microsoft notice may be on a 72-hour reporting clock) [3]
- NIS2 Directive Articles 21(2)(b) and 23 (incident handling and significant incident reporting) [3]
- DORA Articles 9, 17, 19 (third-party ICT incident management for financial entities) [3]
- PCI DSS 4.0 Requirements 6.3 and 10.7 (vulnerability management and detection of control failures) [3]
- NIST SP 800-53 Rev. 5 controls SI-10, AC-3, AU-6 (input validation, access enforcement, audit log review) [3]
- CISA Zero Trust Maturity Model 2.0 (API authorization and continuous monitoring in the Application pillar) [3]

## 10. Official Microsoft artifact: ConnectHealth PowerShell scripts

Microsoft published a set of PowerShell scripts at aka.ms/ConnectHealth/scripts, living in the AzureAD/EntraIDGovernance GitHub repo. Admins can run these scripts to view the categories of tenant metadata their Connect Health service holds. The scripts show current configuration values, not the data actually accessed during the breach, but they reveal what kinds of data the vulnerable API could return. [4]

Scripts in the repo and what they imply about the API endpoints in scope:

| Script | What it reveals about the API |
|---|---|
| GetTenant.ps1 | Tenant identifiers and display names |
| GetServices.ps1 and GetService.ps1 | Registered monitored services (Entra Connect Sync, AD FS, AD DS) |
| GetServiceMembers.ps1 | Per-service server members and sync state |
| GetServiceMonitoringConfigurations.ps1 | Monitoring configuration and alert rules |
| GetForestSummary.ps1 | Active Directory forest summary |
| GetReplicationSummary.ps1 | Directory replication status and timestamps |
| GetTenantPksCertificateDetails.ps1 | Tenant certificate details (likely the endpoint that returned the expired decommissioned-service certificate referenced in the breach disclosure) |

The GetTenantPksCertificateDetails.ps1 script is particularly notable. Microsoft's breach notification confirmed that an expired certificate from a service decommissioned in late 2024 was returned by the API. This script's existence as a published tool indicates the certificate-detail endpoint was part of the public API surface. [2, 4]

## Sources

1. Microsoft's own notification email to affected admins, November 20, 2026. Not published publicly by Microsoft; shared on Reddit and reproduced in Source 2.

2. BleepingComputer. "Microsoft Entra Connect Health flaw exploited to steal tenant data." November 21, 2026. https://www.bleepingcomputer.com/news/security/microsoft-entra-connect-health-flaw-exploited-to-steal-tenant-data/ Accessed 2026-12-03.

3. Aviatrix Threat Research Center. "Microsoft Entra Connect Health Flaw Exploited to Steal Tenant Data." November 21, 2026. https://aviatrix.ai/threat-research-center/microsoft-entra-connect-health-flaw-exploited-to-steal-tenant-data/ Accessed 2026-12-03. Note: vendor blog; technical claims pulled selectively.

4. Microsoft AzureAD GitHub repository. "EntraIDGovernance / ConnectHealth" PowerShell scripts published at aka.ms/ConnectHealth/scripts. https://github.com/AzureAD/EntraIDGovernance/tree/main/ConnectHealth Accessed 2026-12-03.
