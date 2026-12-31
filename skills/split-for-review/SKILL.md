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
