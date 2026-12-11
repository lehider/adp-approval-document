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


## What changed in v4

The earlier design centered on taking findings through mitigation and verified remediation. V4 adds a versioned security model, a registry of application-specific rules, and repeatable checks that can surface policy gaps before the remediation workflow begins. Apiiro and specialist scanners remain inputs and a baseline for comparison.

## How the model stays trustworthy

- **Observed:** A relationship comes from code or configuration. Record the source, revision and affected asset.
- **Declared:** A rule or relationship has a named owner who approved it. Record its version and scope.
- **Inferred:** A relationship is a hypothesis. Keep it provisional and require corroboration before using it to confirm a finding.
- **Current:** Tie each model snapshot to the relevant revision. Refresh affected portions on change and expose stale or missing inputs as coverage gaps.

The authorization map gives reviewers one view of the controls that apply to an entry point, including controls in middleware and shared frameworks. This helps distinguish a genuinely missing control from one enforced outside the handler. Preserve the original scanner evidence and the applicable policy version so another reviewer can check the same decision.

## Organization-specific policy coverage

| Rule family | Expected behavior |
| --- | --- |
| Ownership | Members can view only records permitted under the ownership policy. |
| Roles | Only authorized roles can change a payment limit. |
| Separation of duties | Payment request and approval require two distinct identities. |
| Workflow order | Approval precedes payment release. |
| Financial limits | A refund stays within the applicable payment limit. |
| Data boundaries | Sensitive data stays within its approved security boundary. |
| Required controls | Endpoints handling personal data enforce the relevant authentication, authorization and audit policies. |

Each rule records an owner, scope, source, status and revision. Proposed rules need owner sign-off. Repeatable assertions and synthetic fixtures record expected behavior and support independent verification at closure.

## Change-driven verification

| Trigger | Defensive follow-up |
| --- | --- |
| Code, deployment or permission change | Refresh affected context and rerun applicable approved checks. |
| Scheduled reconciliation | Recheck known policies and surface incomplete jobs. |
| New or revised policy | Evaluate the approved rule across its declared scope. |
| Confirmed issue or corrected behavior | Add a reusable defensive regression case for the policy involved. |
| New model version | Replay previously accepted and rejected findings before expanding usage. |

Each run records its revision, rules checked, results and coverage gaps. Versioned checks, checkpoints and duplicate prevention support repeatable runs. Controls stay scoped, and a person owns merge and rollout decisions.

## Initial delivery and open decisions

| Stage | Deliverable and acceptance evidence |
| --- | --- |
| Baseline | Select one application, freeze the comparison revision, and document the installed Apiiro configuration and specialist coverage. |
| Context | Record code and deployment context with source references. Review the authorization map against documented application behavior. |
| Policy | Agree on a small set of owner-approved rules, with passing and failing synthetic fixtures. |
| Evidence and remediation | Capture the source, policy version, owner, verdict, mitigation expiry, rollback plan and independent closure result. |
| Comparative evaluation | Review findings independently, including findings unique to each toolchain and findings they share. Report severity, false positives, held-out recall and review effort by issue class. |

Key decisions are which application and rules to use, who owns the rules and adjudicates results, where synthetic checks run, and which integrations are permitted and supported. Use the prototype ledger and existing harness where applicable. The production model, adapters, rule registry and comparative scorecard remain design work.

## Risks and limits

| Risk | How the evaluation addresses it |
| --- | --- |
| Missing context or stale relationships | Version the model and make incomplete coverage visible. |
| Unclear business rules | Start with a small approved rule set and retain ownership and policy history. |
| Too much triage noise | Require evidence before promotion and measure precision and reviewer effort by rule family. |
| Limited execution budget | Scope routine checks to affected revisions and budget scheduled runs. |
| Changing model behavior | Compare versions against a held-out set before promotion. |
| Overlap with existing tools | Measure incremental findings and workflow gains on the same assets and revisions. |

ADP's case is strongest where a team needs to connect its own business rules to cross-system evidence and carry verified findings through remediation. The side-by-side evaluation determines how much additional coverage and efficiency it actually delivers.
