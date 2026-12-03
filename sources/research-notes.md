# Research Notes: Microsoft Entra Connect Health Breach (Nov 2026)

> Working document. Every claim here must be tied to a source in the Sources section.

## 1. What is Entra Connect Health

- Service purpose: [fill in]
- Who uses it: [fill in]
- What data it handles: [fill in]
- Where it sits in the Microsoft stack: [fill in]

## 2. Timeline

| Date | Event | Source |
|------|-------|--------|
| 2026-07-23 | Vulnerable API version deployed to production | [source #] |
| 2026-11-09 | Microsoft discovered the flaw | [source #] |
| 2026-11-19 | Server-side fix deployed | [source #] |
| 2026-11-22 | Public disclosure | [source #] |

Exposure window: [calculate days between July 23 and Nov 19]

## 3. The vulnerability

- Vulnerable component: [fill in]
- Type of flaw: [fill in, e.g. broken access control, auth bypass]
- API behavior that was abusable: [fill in]
- How Microsoft detected it: [fill in if stated]

## 4. What was accessed

Confirmed exposed:
- [fill in each item]

Confirmed NOT exposed (per Microsoft):
- [fill in each item]

## 5. Who was affected

- Scope: [fill in]
- Customer types: [fill in]
- Notification method Microsoft used: [fill in]

## 6. Attacker profile

- Attribution: [fill in or "unknown"]
- Motivation (if stated): [fill in]
- Observed post-exploit activity: [fill in]

## 7. Downstream risk

Why this matters even though no passwords leaked:
- [fill in]

## 8. Microsoft's remediation

- Server-side fix: [fill in what they changed]
- Customer-side actions recommended: [fill in]
- Compensating controls suggested: [fill in]

## Sources

1. [Source title] - [URL] - [Date accessed]
2. ...
