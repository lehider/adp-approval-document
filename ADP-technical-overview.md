# ADP technical overview

ADP v4 is designed to extend application security programs that already use Apiiro and specialist scanners. Its proposed advantage is **greater coverage of organization-specific security rules and a single evidence trail from finding to verified fix**. The comparison that matters is the existing toolchain plus ADP versus the existing toolchain alone.

## What ADP adds

| Capability | Existing tool contribution | Additional value from ADP |
| --- | --- | --- |
| Application context | Apiiro maps software architecture, data flow, reachability and runtime exposure. | Connect supported inventory and findings to explicit business rules, responsible owners and verification outcomes. |
| Business rules | Apiiro AI-SAST already analyzes some business-logic and access-control issues. | Give application owners a versioned registry of their own rules, such as tenant isolation and separation of payment duties. Express approved rules as repeatable defensive checks. |
| Coverage across systems | Application, cloud and identity tools each report observations in their areas of coverage. | Relate code, APIs, data classifications and permissions to the same rule. Show where evidence is missing and assign a responsible owner. |
| Finding quality | Specialist scanners detect known code, dependency and secret patterns. | Deduplicate overlapping observations, retain original source evidence, and separate confirmed violations from candidates or unknown coverage. |
| Remediation | Existing scanners and coding tools provide findings or proposed fixes. | Track temporary controls, expiry and rollback, independently check the corrected revision, and retain the check for subsequent releases. |

Apiiro's [Software Graph](https://apiiro.com/platform/data-fabric/software-graph) and [AI-SAST](https://apiiro.com/product/guardian-agent/ai-sast) already cover graph-based context and reachability. The proposed distinction is the combination of owner-approved rules, independently verified evidence, and follow-through across the existing toolchain.

## Six-layer security model

| Layer | Records | Defensive use |
| --- | --- | --- |
| Code | Repositories, revisions, entry points, functions and guards | Identify the code relevant to a policy check. |
| System | APIs, services, dependencies, identities and deployment boundaries | Connect a change to the affected service and owner. |
| Data | Schemas, sensitivity classes and data boundaries | Determine which policies apply to which records. |
| Business rules | Expected controls, scope, rule owner and version | Make policy expectations explicit and testable. |
| Threat and control context | Public weakness categories, advisories and defensive controls | Classify findings and inform remediation priorities. |
| Evidence | Source references, verdicts, mitigations, fixes and check outcomes | Track decisions from discovery through closure. |

Observed relationships carry a source and revision. Inferred relationships remain provisional until verified. Rules proposed from existing code require owner review. Missing evidence is recorded as unknown coverage.

## Finding lifecycle and safeguards

1. Import observations from supported tools and deduplicate them by asset, revision and rule.
2. Evaluate affected controls against approved security rules. Keep candidates with incomplete evidence separate from confirmed findings.
3. Rank confirmed findings by business impact and exposure. Track severity and confidence separately.
4. Assign an owner and record any temporary control, its expiry, and the permanent fix and rollback plan.
5. Independently verify the fix with a defensive assertion on synthetic data in an isolated environment. Retain the assertion as a regression check.
6. Record the outcome in a tamper-evident ledger. Checkpoints allow interrupted jobs to resume without duplicating findings.

For example, the owner of a claims application can define the rule that members may access only their own records. The finding record links that rule to the relevant revision, policy evidence and team. Closure records whether the corrected revision preserves access to the member's own records and enforces the boundary in synthetic fixtures.

## How to demonstrate the advantage

Evaluate the baseline tools and the baseline plus ADP against the same application revisions and scope. Use independent adjudication and a held-out set of confirmed issues. Report results by issue class so gains in business-rule coverage remain visible alongside baseline scanner coverage.

| Measure | What a useful improvement looks like |
| --- | --- |
| Additional confirmed findings | The combined workflow surfaces material policy violations the baseline missed. |
| Recall on held-out findings | The combined workflow preserves detection of known issues while adding coverage. |
| Precision and triage effort | More surfaced findings are substantiated, or teams spend less time per confirmed finding. |
| Verified remediation | More fixes have independent closure evidence, with measurable time to containment and verified resolution. |

## Implementation status

The v4 design describes an existing prototype ledger and parts of the test harness. The six-layer model, production adapters, and comparative advantage still require validation. The initial evaluation is scoped to one application, a small set of approved business rules, and a side-by-side comparison with the existing tools.
