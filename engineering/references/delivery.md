# Collaboration and delivery

English · [简体中文](delivery.zh-CN.md)

Select the parts the user needs. A small function change alone does not call for a PR, workflow, or release plan.

## Verification and unit tests

- Name the behavior each assertion protects. Pick inputs that distinguish a faulty implementation from a correct one. Keep each test focused on one concept, using multiple assertions where they clarify that behavior. Parameterize distinct boundaries and avoid mirroring the implementation.
- Check existing tests and their maintenance cost. Extend an appropriate case when possible. Real regressions, important invariants, API compatibility, and consequential failure paths merit lasting coverage. Follow the repository's rules for admitting new tests.
- Use unit tests for pure logic, integration tests for cross-module arguments and protocols, end-to-end tests for user outcomes, and benchmarks for speed and resource claims. Substitute uncontrollable external dependencies while exercising the real path under test. Check the outcome beyond a mock call.
- Fix inputs and control time, randomness, and concurrency. Distinguish undiscovered tests, skips, environment failures, and passes. Report the working directory, dependencies, commands, results, and uncovered paths needed for reproduction.

## Small and stacked PRs

- Give each PR one independently verifiable goal. Ship the implementation with its tests and necessary documentation. Separate unrelated formatting, mechanical renames, and behavior changes. Size the PR by review effort and rollback risk.
- Start independent work from the main branch. Stack PRs when each layer merits separate review and depends on its parent. Target the main branch with A, A with B, and B with C. Link related PRs and state comparison bases and merge order.
- Verify each layer's delta and the full stack. Record the parent tip before merging it. After a squash merge, replay only the child's unique commits onto the updated base. Recheck the diff and rerun tests. Avoid duplicating the parent changes. Leave shared history intact unless the user asks to rewrite it.
- Use the project's PR template. Explain motivation, counterexample, cause, scope, tradeoffs, related issues, reproducible checks, compatibility, and risks. For output or performance changes, describe the conditions under which accuracy and speed were compared. Respond to review comments with specific locations and evidence for accepting or declining suggestions.

## Refactoring and maintenance

- Record behavior and resource usage before editing. Compare current behavior with the intended contract so a bug does not become a permanent requirement. For pure refactors, compare outputs, side effects, and errors on identical inputs. For fixes, retain a check that catches the old defect.
- When migrating multiple callers, add a compatible entry point, migrate and verify consumers incrementally, then remove the old path once no callers depend on it. Account for mixed versions and rollback reads when storage formats change.
- Record why cross-module decisions were made, what alternatives were considered, and when to revisit them. Keep API documentation, examples, and tests consistent with behavior. Put operational and migration instructions in a changelog or runbook.

## CI/CD and releases

- Reuse existing workflows. Run quick checks first, then select integration, hardware, or end-to-end tests according to impact. Verify triggers, the actual commit tested, dependencies, caches, failure propagation, and skip conditions. Keep release credentials away from untrusted PR code.
- Separate releases from ordinary test jobs and grant only necessary permissions. Trace each artifact to its version and commit. Test a clean installation, a smoke path, and an upgrade using the actual artifact. Document compatibility changes, rollback version, owner, and metrics to watch.
- Define rollout and stop conditions, identify a recoverable previous version, and plan recovery for irreversible migrations. Check real clients and alerts after release. Report static checks, remote CI, draft creation, publication, and deployment separately. Claim only the stages you verified.
