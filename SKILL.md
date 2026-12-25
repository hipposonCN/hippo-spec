---
name: hippo-spec
description: Handle changes to lasting behavior contracts or ownership, handoffs and delegation, cross-repo delivery, and high-risk actions involving permissions, official data writes, external delivery or release. Skip routine tasks unless required.
---

# Hippo Spec

Follow project rules. Keep routine work direct unless the user or project requires this protocol. Use the current task or conversation without adding a second ledger.

## Scope

Identify the observable outcome, owner, baseline, permitted changes, acceptance evidence and authorized endpoint from the request and current project records. Resolve only gaps that change the decision. Keep diagnosis and review read-only unless implementation is authorized. Never infer permission to push, merge, activate or send.

- For a lasting change to promised behavior, permissions or ownership, update only the affected requirement and acceptance examples in the [current record](references/full-lifecycle.md). A fix restoring agreed behavior needs no new spec.
- For cross-repository work, pin affected versions and verify the actual combination. On resumption, check that the assignment and authority still apply.
- For high-risk actions, follow the applicable review and approval rules, tools and gates. Written guidance grants no access and proves no enforcement.

## Hand off

Only across agents or sessions, pass `hippo_spec_context` in the existing task or message. Link to accessible, versioned facts once. Include applicable fields:

- `active_change`, `current_slice`, `scope_lock`: effective task and revision, immediate goal, allowed systems/files and exclusions.
- `ownership`, `standard_and_map`: owner, checkout and base SHA, isolated writable resources, relevant standard and map paths with revisions.
- `delivery_target`, `acceptance_evidence`, `return_evidence`: authorized endpoint, checks and existing proof, where to return the candidate, diff, raw results, blockers and next owner.

Only the coordinator may delegate, and only when authorized. Assignments can only narrow scope. Keep one writer per worktree or shared resource. Reviewers stay read-only until an explicit transfer. Return fixes to the original owner and task.

## Verify and finish

Verify the outcome through the affected user path. Reuse evidence only for unchanged relevant inputs and retain its identity. A missing or skipped required check without valid prior evidence blocks that claim, even on exit zero. Keep original failures and assertions.

The owner follows through to the authorized endpoint, including necessary CI repairs on the same PR when PR delivery is authorized. Distinguish local results, PR checks, merge, activation and runtime readback. Report evidence and gaps, then stop. Update affected map entries when their instructions or evidence change.

## When needed

- [Verification and review](references/engineering-discipline.md) for uncertain checks, [project verification](references/project-verification.md) for missing or stale user paths. Prove a new procedure on one real in-scope path before calling it ready.
- [Delivery](references/generic-delivery.md) for host-specific PR, CI, browser or wait operations. Use only the matching adapter.
- [Boundary examples](references/routing-examples.md), [other skills](references/skill-composition.md), [installation](references/hosts.md) and [method evaluation](references/method-evaluation.md) for those specific decisions.
