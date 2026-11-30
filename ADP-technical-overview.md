# ADP technical overview

ADP is a proposed application security coordination layer. It brings together findings from existing tools, supporting evidence, mitigation status, and independent checks of fixes.

| Component | Responsibility |
| --- | --- |
| Tool adapters | Import scanner findings, application context, remediation status, and monitoring signals. |
| Policy and scope | Enforce asset boundaries and least-privilege access. |
| Evidence store | Record the source, affected revision, applicable rule, supporting evidence, and verification outcome. |
| Prioritization | Keep severity and confidence separate. Use exposure and business impact to order work. |
| Remediation tracking | Record temporary controls, expiry, permanent fixes, and rollback plans. |

## Finding lifecycle

1. Import and deduplicate findings against the affected asset and revision.
2. Check each observation against the application policy and available evidence. Keep unsupported candidates separate from confirmed findings.
3. Route confirmed findings to the responsible team and track temporary controls and their expiry.
4. Verify fixes independently in an isolated environment using synthetic data. Retain a defensive regression test.
5. Track incomplete checks and unknown exposure separately from confirmed findings.

For example, if a read-only agent's role gains write permission, the finding records the configuration and the expected access policy. Closure requires evidence that the corrected role blocks writes while legitimate reads still succeed.

## Status

The design describes a simulated core prototype. Integrations, production coverage, and performance improvements remain unverified.
