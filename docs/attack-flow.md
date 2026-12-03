# Attack Flow: Microsoft Entra Connect Health API Breach

This document reconstructs how the breach worked, based on the public facts in `/sources/research-notes.md`. Microsoft did not publish the specific endpoint or the exact authorization failure, so some of what follows is reasoned inference marked as such.

## 1. What Entra Connect Health is

Entra Connect Health is a Microsoft-hosted cloud service that monitors the health of a company's on-premises identity infrastructure (Entra Connect Sync servers, AD FS farms, and Active Directory domain controllers). It does not store user credentials, emails, or files. It stores monitoring metadata about the tenant: admin and technical contact emails, tenant IDs, display names, initial domain names, country and region, license tier, directory sync status, sync timestamps, and Connect Health onboarding status.

Three components interact with the service:

- **Connect Health agents**: small programs installed on customer on-premises servers that send health telemetry up to the cloud service.
- **Connect Health cloud service (the API)**: receives telemetry from agents, stores tenant metadata, and serves data back to the admin interface.
- **Microsoft Entra admin center (the UI)**: the web portal where a human admin views Connect Health data for their own tenant.

## 2. How authorization was supposed to work

Every API call to the Connect Health cloud service should pass two checks:

1. **Authentication**: Is the caller a real Microsoft identity (valid token)?
2. **Authorization**: Is the caller authorized to see data for the specific tenant they are asking about?

The second check is what fails in this class of vulnerability. In the OWASP API Security Top 10, this pattern is called **Broken Object Level Authorization (BOLA)**. The server accepts the request because the caller is authenticated, but fails to verify the caller is permitted to access that specific resource.

## 3. The vulnerability (reconstructed)

Microsoft states only that "a vulnerability in the Entra Connect Health API" allowed "unauthorized read-only access to tenant-level metadata." No CVE was assigned and no technical mechanism was disclosed. Based on the symptoms described, the most consistent interpretation is a BOLA-class flaw on one or more Connect Health API endpoints, where an authenticated caller could request metadata for any tenant by supplying that tenant's ID in the request.

The scripts Microsoft published at `aka.ms/ConnectHealth/scripts` indicate which endpoint families held the exposed data. The endpoint behind `GetTenantPksCertificateDetails.ps1` is a strong candidate for the one that returned the expired decommissioned-service certificate referenced in the breach notification.

## 4. Attack steps (reconstructed)

The attack did not require sophisticated tooling. The barrier to entry was low:

**Step 1: Obtain any valid Microsoft identity.** A trial tenant, a free developer account, or an existing tenant the attacker already controlled would work. Cost: zero to minimal.

**Step 2: Acquire tenant IDs for target organizations.** Tenant IDs are not fully secret. Many are discoverable through public Microsoft endpoints (such as `https://login.microsoftonline.com/<domain>/.well-known/openid-configuration`) or inferable from public DNS records, documentation, and prior disclosures. An attacker could script the collection of thousands of tenant IDs from public sources.

**Step 3: Send authenticated API requests against the Connect Health endpoints for each target tenant ID.** Requests pass authentication because the caller holds a valid token. Requests pass authorization because the server fails to check tenant membership for the requested resource.

**Step 4: Parse and store the returned metadata.** For each tenant: admin and technical contact emails, tenant display name, initial domain, region, license tier, sync status, and the stray expired certificate.

**Step 5: Repeat and enumerate.** The attack scales as fast as the attacker can issue requests. Microsoft's own telemetry review after discovery confirmed unauthorized API calls, but the number of tenants read has not been published.

## 5. What was not possible

The following remained protected, per Microsoft's statement:
- No user passwords, hashes, or authentication tokens
- No valid cryptographic keys
- No on-premises server or AD topology details
- No Azure subscription information
- No ability to make changes (read-only exposure only)

The attacker gained a high-quality targeting dataset. The attacker did not gain access to the tenants themselves.

## 6. Why detection failed for 109 days

Three contributing factors can be reasoned from the public facts:

- **Normal API traffic patterns include high-volume reads.** Connect Health agents and admin UIs legitimately pull large amounts of metadata. Anomalous reads blend in.
- **No tenant-level audit visibility for cross-tenant reads.** A customer tenant cannot see API calls made by another party against its own tenant ID at the Microsoft service layer. Only Microsoft can.
- **No CVE or MSRC advisory until after the fix.** Industry-wide detection content (SIEM rules, threat hunts) could not be written against an undisclosed flaw.

## 7. Where defenders can hunt now

The public facts point to two places customers can still look for downstream signals after the exposure window:

- **Entra audit and sign-in logs**: look for sign-in anomalies for the specific admin accounts whose emails were in the exposed dataset.
- **Mail security telemetry**: look for targeted phishing addressed to those admin accounts, especially messages impersonating Microsoft support or internal IT.

These hunt directions become the basis for the detection rules in Phase 3.
