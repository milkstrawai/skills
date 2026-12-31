---
name: split-for-review
description: Organize a change into focused pull requests and small commits that read as a walkthrough. Use when asked to split a PR, plan a stack of PRs, break up a large commit, or clean up Git history for review.
license: MIT
---

# Split for review

Write for someone who knows the product and is seeing the implementation for the first time. Give each PR one question to answer and each commit one step toward the answer. Aim for about two minutes of review per commit.

A request for a plan is read-only. Follow the user's instructions and the repository's workflow for commits, history rewrites, pushes and PR updates.

## Understand the change

For new work, trace the user flow and dependencies. Sketch the PRs and commit titles before editing, then refine them against the actual patches.

For existing work, read the combined diff against the original base and each PR's diff against its parent. Check for uncommitted work and identify what the user has already reviewed. Use the history for context and design the order around the final behavior.

## Choose the PRs

Start with one PR. Split by what reviewers can judge separately. For each split, name the decision it makes easier to review or the distinct audience it serves. A single decision can span the database, API and UI.

Put dependencies first. Two independent PRs can share a base when either can land first. Remove an old interface after its last caller moves.

PRs in a stack can ship together. Require independent deployment only when the user or project requires it. Mention known constraints that affect the split.

Reuse an open PR where its discussion still fits. When authorized, update titles, descriptions and links. If a reviewer might think something is missing, point to the PR that covers it.

## Order the commits

- Write short titles that name the effect in the repository's style. Introduce a rule before its callers, then follow the user flow through its consequences.
- Judge complexity by the decisions a reviewer must make. Matching search terms, ranking results and highlighting matches can be three commits in one file. The same test setup edit in fifteen files can be one commit.
- When a file moves and changes substantially, commit the move first so the edits are easy to see.
- Keep helpers with their first caller, generated files with their source, and focused tests and docs with the behavior they explain. Put fixtures with their first use and a test spanning several steps with the last step it needs.
- Isolate irreversible changes with their safeguards. Explain subtle risks in a short commit body.
- Show the final implementation the first time. Intermediate commits may leave the feature incomplete unless the user or project requires each to pass. If splitting further requires throwaway code, keep the larger step and explain why.

## Show the review order

Recommend one plan, starting with the first PR to merge. For each PR, give its base, review question, audience and commit count. List commit titles, scope, reason for the order and estimated review time in a table. Name methods or hunks when a file spans commits. Flag steps likely to exceed two minutes.

Read the titles alone, then walk the patches in order once they exist. Can a reviewer understand the code and comments without looking ahead? Move explanations beside the concepts they describe. Split independent decisions and join fragments that only make sense together.

## Preserve review progress

During active review, put each fix and its tests in a separate commit on the PR that owns the change. After restacking, use `git range-diff` to check for unintended changes to reviewed patches. Highlight new fixes for returning reviewers.

When the user asks to clean up history, fold corrections into the commits they fix. For noisy histories, compare per-file totals from `git log --numstat` and `git diff --numstat` over the same range. Inspect repeated edits for logic that gets replaced later.

## Apply the split

When asked to split the work, create the branches and commits locally. Push or open PRs only when authorized.

For a history rewrite, preserve the implementation. Keep existing PR boundaries and order unless the user asks to change the split. Report bugs separately.

Before rebuilding, record the original base, branch tips and expected remote heads. Keep the originals recoverable. Include any requested local edits in the target snapshot and protect unrelated work.

1. Build one branch per PR in dependency order. Start from the agreed base or the completed tip of the parent PR. For rewrites, use temporary branches until verification passes.
2. For each planned commit, implement that step or take its files and hunks from the snapshot. Stage only that change, inspect `git diff --cached`, then commit.
3. If a parent branch changes, replay only the child's own commits onto the new parent tip. Repeat for each descendant in order.

## Verify the result

- For a rewrite, compare the original and rebuilt Git tree IDs at **every preserved PR tip** with `git rev-parse 'OLD^{tree}' 'NEW^{tree}'`. Each pair must match. A matching final tree alone can hide changes moved into the wrong PR.
- When boundaries change, verify the combined result against the original target and inspect each new PR's diff against its parent. For independent branches, compare their combined result in an isolated checkout.
- Check ancestry, read the commits in order and run the required checks. If independent deployment is required, verify each PR separately. Resolve unexpected differences before replacing branches or bringing in new commits from the base branch.
- When authorized to push rewritten history, use `--force-with-lease=<ref>:<expected-sha>` per branch. Prefer `--atomic` for coordinated updates when supported. If a remote head moved, inspect the new work first. Verify published tips, PR bases and links.

Return ordered commit links or local hashes. State what stayed identical, which checks ran and what remains local.
