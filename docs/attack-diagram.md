# Attack Flow Diagram

Visual walkthrough of the Nov 2026 Microsoft Entra Connect Health breach and where each detection rule in this repo applies.

```mermaid
flowchart TD
    V1[Jul 23 2026<br/>Vulnerable API code<br/>deployed to production]
    V2[Attacker exploits missing<br/>tenant-level authorization check]
    V3[API returns tenant metadata<br/>for any tenant ID passed in]
    V4[Attacker collects:<br/>admin emails, tenant IDs,<br/>license tiers, sync status,<br/>expired certificate]
    V5[Nov 9 2026<br/>Microsoft discovers flaw<br/>109 days later]
    V6[Nov 19 2026<br/>Server-side fix deployed]

    D1[Downstream: targeted<br/>spearphishing against<br/>exposed admins]
    D2[Possible admin<br/>account takeover]
    D3[Persistence:<br/>inbox rules, forwarding,<br/>privileged role additions]

    R4[Rule 04<br/>Phishing]
    R123[Rules 01, 02, 03<br/>Sign-in anomaly]
    R56[Rules 05, 06<br/>Persistence and escalation]

    V1 --> V2 --> V3 --> V4
    V4 --> V5 --> V6
    V4 --> D1 --> D2 --> D3

    D1 -. detected by .-> R4
    D2 -. detected by .-> R123
    D3 -. detected by .-> R56

    style V1 fill:#ffe0e0,stroke:#990000
    style V2 fill:#ffb0b0,stroke:#990000
    style V3 fill:#ffb0b0,stroke:#990000
    style V4 fill:#ff8080,stroke:#990000,color:#000
    style V5 fill:#fff0b0,stroke:#996600
    style V6 fill:#b0ffb0,stroke:#006600
    style D1 fill:#ffd0a0,stroke:#aa5500
    style D2 fill:#ffd0a0,stroke:#aa5500
    style D3 fill:#ffd0a0,stroke:#aa5500
    style R4 fill:#b0e0ff,stroke:#003366
    style R123 fill:#b0e0ff,stroke:#003366
    style R56 fill:#b0e0ff,stroke:#003366
```

## How to read the diagram

- **Red boxes** = the breach itself (what happened at Microsoft).
- **Yellow box** = the moment of detection (109 days in).
- **Green box** = remediation.
- **Orange boxes** = downstream attacker activity that YOU can see in your own tenant.
- **Blue boxes** = where the detection rules in this repo apply.

Dotted arrows show which rule catches which downstream step.

## Summary of coverage

The repo's 6 rules cover three distinct stages of the post-breach kill chain:

1. **Reconnaissance delivery**: targeted phishing against admins (Rule 04).
2. **Account takeover**: anomalous sign-in behavior on admin accounts (Rules 01, 02, 03).
3. **Persistence and escalation**: mailbox-rule changes and privileged role assignments (Rules 05, 06).

The pre-disclosure reads against Microsoft's API are not detectable in customer telemetry. Anything downstream of that initial exposure is.
