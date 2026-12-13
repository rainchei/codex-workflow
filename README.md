# Codex development workflow

Use one approved, independently testable change per goal. Keep the human responsible for scope and acceptance. Let Codex carry the work between those decisions.

## Adopt in another project

1. Start Codex CLI in the target repository. Check Git status, applicable `AGENTS.md` instructions, available skills and test commands. Confirm the client supports `/goal` and that Superpowers is available. Use the project's existing toolchain.
2. Give Codex this guide as a reference or copy only the relevant working agreements into the project's existing instructions. Add project-specific build, test, review and permission rules there. Keep paths repository-relative. No runtime, plugin copies or global configuration changes are required by this guide.
3. Pick a small change with observable behavior. Agree on permitted files, verification and approval boundaries. Use the three phases below. The [pilot record](docs/pilot.md) shows an example and the limits of the evidence.

## 1. Interactive design and planning

Start in ordinary chat. Use Superpowers `brainstorming` to resolve consequential choices and approve the design, then `writing-plans` to prepare the execution sequence. Prefer existing authoritative project documents. Otherwise use the Superpowers conventions below.

| Artifact | Minimum useful content |
| --- | --- |
| `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` | Outcome, scope, exclusions, decisions, numbered acceptance criteria and human checks |
| `docs/superpowers/plans/YYYY-MM-DD-<topic>.md` | Link to spec, ordered tasks, affected paths, tests and expected results, review and stopping points |

Have the human approve both exact revisions before implementation. Record the decision against those revisions in the existing review channel or artifacts. Keep the approved baseline identifiable even when progress checkboxes change. Reopen approval for material scope or design changes.

## 2. Approved autonomous execution

Start the native goal **after approval**. Replace the placeholders in this example.

> /goal Implement the approved <spec path> using <plan path> within <scope>. Use one writer. Run <checks>, obtain independent review, resolve findings and reverify. Finish when ready for human acceptance. Stop for scope changes, missing permission or genuine blockers. No commits or pushes.

1. Check that `/goal` shows the intended active objective. Confirm the worktree and baseline. Preserve unrelated edits. Use Superpowers `executing-plans` (Native) for sequential work. Apply project permissions even where a skill suggests committing.
2. Work in small increments. For testable behavior, observe a meaningful failing test, implement the smallest fix, then rerun and refactor. Use `systematic-debugging` for unexpected failures. Check runtime behavior when static checks cannot establish correctness.
3. Keep progress, evidence, deviations and the next step in the existing plan or execution ledger. For recovery, reconcile that record with the actual files, Git state and current tests before continuing.
4. Use `requesting-code-review` for a fresh, read-only reviewer. Include the approved artifact paths, scope, changed and untracked files, and verification commands. Ask the reviewer to check original sources and report what they independently ran. The writer evaluates findings, fixes confirmed issues and repeats affected checks. Re-review material changes.
5. Apply `verification-before-completion`. Map each criterion to fresh evidence, run the relevant suite, inspect logs and report remaining limitations. Mark the goal complete only when its stated engineering outcome is verified.

### Goal and session recovery

- `codex resume` reopens a conversation. Check goal status separately with `/goal`.
- Use `/goal pause` for a planned interruption and `/goal resume` for a paused goal. Verify active status before relying on automatic continuation.
- For a blocked goal, resolve the blocker and have the human use the client's available goal controls. Approval alone may leave it blocked. If it stays blocked, stop and agree how to restart from the verified checkpoint. Do not silently switch to ordinary execution or count it as goal usage.

See the [OpenAI Goals guide](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex) and [Codex CLI guide](https://developers.openai.com/codex/cli/features). The documented pause/resume path does not establish blocked-state recovery on every client.

## 3. Human acceptance and closure

Present the change, reproduction steps, automated results, independent review and outstanding human checks. The human accepts or requests changes. Keep human acceptance distinct from goal completion. Seek explicit authorization before committing, pushing, publishing, destructive cleanup or changing shared configuration. Review the exact staged diff before an authorized commit.

## Keep context small and verifiable

- Retrieve progressively. Start with instructions and approved artifacts, then search for relevant symbols, tests and configuration. Open only the necessary skill sections and version-matched upstream documentation. Recheck sources when a decision depends on them.
- Use retrieval-augmented generation (RAG) when context is large or changes frequently. Search existing repository and documentation sources on demand, preserve paths or links, and verify retrieved excerpts in context. An index is optional.
- Default to one writer. Delegate separate read-only investigations only when specialization or independence justifies another context. Give each agent a focused question and source references. Return findings directly to the writer without human message relaying.
- Reuse stable decisions, avoid transcript copies and start a fresh session for unrelated work. Save reasoning effort on repeated discovery, never on correctness, tests or review. Report token savings only with comparable measurements covering all participants.
