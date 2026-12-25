# Review and verification

Use the relevant section when the project's own instructions leave a decision open. Its mandatory checks and authorization boundaries still apply. For unresolved questions, [diagnosis](diagnosing-bugs.md) and [domain modeling](domain-modeling.md) are optional.

## Review

Follow the verification requirements below when behavior or a verification procedure changes. For a documentation-only change, use applicable document/package checks; do not manufacture application tests.

Pin the reviewed diff and inspect both requested behavior and repository rules. Follow the applicable risk policy for independent review and merge authority.

A blocking finding needs an actionable defect with a concrete trigger and code/evidence trace, a failed check, or a cited requirement/rule violation. A runnable test is useful but not the only valid evidence of a defect. Subjective smells, speculative risks, and unsolicited redesigns are non-blocking.

After fixes, rerun affected checks and revisit affected findings. Broaden review only if the repair changes other relevant behavior or invalidates previous evidence. Do not repeat open-ended review until no model suggests improvements, and do not stop with a known substantive defect merely because one review has run.

Bound review rounds. After the first pass, review the diff since the last reviewed candidate, unresolved findings, and affected call chains. Do not repeat adjudicated findings; report a defect class once with its locations. After three fix rounds that still yield new blocking findings, stop the loop, reconsider the approach, and report the blocker. The limit does not waive a known substantive defect.

Mark defects already present in the PR base as pre-existing, with base evidence. They do not block this candidate unless the change newly exposes or worsens them or repository policy requires otherwise. Severity follows concrete impact: a substantive P2 is not merely a style nit. When a defect class recurs, fix its source in repository rules, lint, or a regression check.

Before merge, inspect the current candidate and all automated review findings. Use the installed pr-review-closeout skill when available. Reply and resolve bot threads only with an evidence-supported outcome (fixed, rejected, intentional, pre-existing, or not-material) within the PR's existing authorization; unknown or uncorrected substantive findings stay open. Human threads stay with their owners. Required review must cover the current candidate; missing or stale results are not passes. Requesting review of a new commit is separate from rerunning CI: reruns follow check inputs and evidence reuse, not a SHA change alone. Review coverage does not replace the PR's applicable CI, independent acceptance, or human approval. Risk paths set review depth and who merges; a finding's severity follows its impact. Only the machine owner merges high-risk PRs under the applicable risk policy.

## Agent-operated verification

The implementation owner must be able to understand the task, execute it, verify the relevant user behavior, and deliver inspectable evidence before parallelism is expanded. Start from the project's feature map, launch scripts, tests, and existing receipts. Classify them as reusable, invalidated by relevant changes, or missing; do not rebuild an existing harness or rerun unrelated historical acceptance.

### Select checks by the behavior at risk

| Change | Required verification when applicable |
| --- | --- |
| Bug or new behavior | Demonstrate the original symptom or missing behavior, implement the smallest change, and verify the desired result. Reuse a regression test or add one when it provides durable value; test observable behavior rather than copying implementation structure. If pre-fix reproduction is unavailable, preserve that limit instead of fabricating a red run. |
| UI interaction | Drive the real relevant screen with the available browser/app harness. Observe the action and resulting state, keyboard/viewport/reload behavior where affected. A screenshot alone or an API-only call does not prove the UI path. |
| CLI/API/library | Use the actual public command, endpoint, or exported interface. Check outputs, exit/status codes, relevant side effects, and specified error paths. |
| Durable writes or external boundaries | Use isolated synthetic state and the supported engine/package through the designated entry point. Verify persisted receipts and independent readback; check rejection, replay, lost-response and refresh invariants where relevant. Mocks prove only their declared boundary; do not bypass gates or substitute fabricated success receipts for a required real write. External delivery still requires authorization. |
| Performance | Capture comparable before/after measurements on the affected path with identified versions and inputs. Collect profiles or memory data only when needed to resolve the actual issue. |
| Integration or release | Validate the actual combined candidate and required package/activation/readback layers. Independent branch passes do not prove combined behavior; formal package requirements cannot be replaced with test-created attestations. |

Run type/static checks and affected tests during development, then the project's mandatory integration checks. Existing valid evidence may satisfy an unchanged layer when its code, inputs, interfaces, dependencies, and relevant environment remain compatible; retain its original identity. A required test that is skipped or not run without applicable reusable evidence is blocked, even if the process exits zero. Record setup failure separately from product failure. Never weaken an assertion or silently drop a requirement to make CI pass.

### Make verification executable by the next agent

Keep the procedure in the existing project verification Skill, harness documentation, or feature-map entry. Add a helper only for a concrete missing execution capability. Supply real commands/handles for that project, not an untested generic recipe:

1. **Prepare and identify:** checkout/build version, dependencies, test fixture, permitted data roots, available tools and authorization. Reuse the approved runtime; do not change interpreters or production configuration to make a test run.
2. **Launch and check health:** exact existing startup command and readiness probe; confirm the expected build, instance, port ownership and data binding. Short-lived commands need no background server. Check authentication only when required and within scope; never log credentials.
3. **Operate:** enter through the mapped user-facing path and perform the relevant actions with stable selectors or commands. Exercise specified failure conditions and verify what must remain unchanged. Do not use internal setters to manufacture the outcome the entry point should produce.
4. **Observe and preserve:** save commands, inputs/fixture identities, code versions, raw logs, exit/pass/fail/skip results, relevant screenshots/responses, receipts and before/after state. Distinguish observed effects from inferred ones, and mocks from real components. A dry-run label alone does not prove absence of effects.
5. **Clean up and hand over:** stop only instances created by this verification, identified by owned handles/PIDs; never broad-kill a process name. Remove only owned temporary state, including after failed attempts. Verify that evidence survives cleanup and give the next agent the reproducible command and evidence location.

Execute a new or materially changed procedure end to end once on at least one mapped feature before declaring the procedure delivered. One successful pilot validates only that feature/path, not the whole product. If it cannot run safely with current tools/access, identify the missing capability and mark it draft/blocked; do not shift routine log/screenshot transport onto the user or claim a text review is execution.

Independent review must inspect the fixed candidate and direct evidence rather than only the author's summary. When independent execution is required, reproduce the specified public path in an isolated environment; when only code review is possible, label that limitation.

### Validate method changes and domain conclusions separately

Package lint only establishes package integrity. For a substantive change to an execution/verification Skill, exercise a representative task using the changed method and inspect the resulting actions and raw artifacts. Keep task, fixture, code and environment fixed for before/after comparisons when claiming improved agent behavior; report outcomes, human intervention and failed attempts rather than treating token use, more agents or a reviewer opinion as proof. A reasoning-only scenario review is not an executed workflow.

In research or other judgment-heavy products, engineering correctness and domain quality are separate acceptance layers. Use the project's frozen cases and domain criteria for evidence support, temporal validity, counterevidence and reasoning where required. A valid schema, open page, or successful write does not establish the research conclusion. This does not authorize live research or introduce domain requirements into unrelated projects.

Method provenance is recorded in [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md). Source links are attribution, not runtime inputs or additional completion authorities.
