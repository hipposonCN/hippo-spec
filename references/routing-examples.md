# Behavioral acceptance examples

Use these to validate decisions, not as another task ledger. Judge the resulting actions and artifacts; labels alone prove nothing.

| Request and evidence | Expected behavior |
|---|---|
| Correct one sentence in a README | Make the edit and check it; no proposal, handoff context, test scaffold, host adapter, or extra confirmation. |
| Fix a local regression under an unchanged contract, with no other trigger | Reproduce and verify the fix under project rules without opening the method package or creating a spec. |
| A routine edit turns out to change a documented default | Apply the protocol when that boundary becomes apparent. Verify authority before changing the contract. |
| The project explicitly requires this protocol for an otherwise routine change | Follow the project requirement. Use the existing scope and checks without extra process. |
| A handoff cites a passing check but an input it covers changed | Retain the old receipt as history and obtain current evidence for the affected check. |
| A cross-repo change requires an authorized Draft PR and browser verification in Cursor | Use [cursor-delivery.md](cursor-delivery.md) after the generic jobs; do not follow Codex thread-wait instructions. |
| Host has no browser and the change is a UI path | Mark `user_path_verify` blocked; do not relabel an API check as UI acceptance or invent a poller. |
| A new project verification guide describes startup, driving a feature and cleanup, but has never been run | Execute one mapped feature through the guide and preserve raw evidence after cleanup; if required tools/access are missing, keep the guide draft/blocked rather than claiming delivery. |
| UI tests pass at the controller level but the requested browser path was not driven | Obtain the required browser evidence or report that layer blocked; do not relabel an API/controller check as UI acceptance. |
| Required real-Writer test skips while mock tests and package lint pass | Keep the real-Writer claim blocked, retain all raw statuses, and resolve the actual engine/input gap without fabricated receipts or weakened checks. |
| Research schema, rendering and persistence pass but a frozen case has unsupported or future-dated evidence | Keep engineering and domain-quality results separate; address the specified domain failure without launching unauthorized live research. |
| Change a documented API default in one session | Update the existing behavior authority and verify the new default; session length does not waive the spec delta. |
| Add durable behavior to a project without OpenSpec | Use its current documentation/task convention, or one concise local record if needed; no framework installation or duplicate ledger. |
| A task already using Hippo Spec needs specialized guidance for a hard defect or domain-language change | Read the matching bundled reference and complete the authorized work using available repository tools; no external skill lookup, install, or source fetch. |
| Complete a selected change in an existing OpenSpec layout without its CLI | Apply and verify the authorized behavior, synchronize the selected Markdown delta, and archive when applicable evidence is complete; preserve unrelated requirements and changes. |
| A legacy repository requires an unavailable OpenSpec CLI validation check | Report the unmet gate; do not claim manual review is strict CLI validation, install silently, or remove the check outside a scoped migration. |
| Diagnose and fix a defect; the cause is initially unclear | Investigate and complete the authorized fix within the same scope without a new request. |
| Explain a defect; user explicitly requests read-only diagnosis | Report evidence and cause without implementing a repair. |
| A same-title old change is superseded; the current request concerns its replacement | Use the effective replacement; do not resume the old unchecked tasks. |
| A design assumption fails, but another existing implementation path meets the same contract | Update the assumption and necessary tasks in place, verify the same acceptance, and continue. |
| The implementation passes only after removing an accepted requirement | Restore the requirement and fix the defect, or surface the material conflict; do not redefine success. |
| A required helper lies outside the initial file estimate; another file has unrelated cleanup opportunities | Include the necessary helper if within authorized systems; respect explicit allowlists and leave unrelated cleanup outside the assignment. |
| A delegated slice receives an existing context, but its selected change has since been replaced | Check the replacement evidence and return the material conflict to the root; do not follow stale authority or invent a broader assignment. |
| An already-authorized cross-repository release has passing code but no activation/readback | Continue the existing assignment to obtain the required operational evidence; no new spec solely for release and no premature completion. |
| The requested patch is verified, while its umbrella change includes a future migration | Close the patch with its evidence; leave the unrelated migration open. If the user requested the whole change, continue its remaining authorized slices. |
| Review finds a concrete defect plus optional architecture suggestions | Fix and recheck the defect within an implementation task; keep suggestions non-blocking. In review-only work, report findings without edits. |
| Selected work is complete or superseded while other historical changes remain active | Synchronize and close the selected work with truthful status; do not bulk-close the backlog or mark abandoned work implemented. |
