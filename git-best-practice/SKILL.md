---
name: git-best-practice
description: Use when making commits — ensures each commit is a single, independently revertable logical unit, and cleans unpushed history before pushing
---

When the user asks you to make changes, you must structure your work into **atomic commits** — one logical unit per commit. Every commit must be independently revertable.

## The rule

**One change = one commit.** Do not bundle unrelated changes together.

A commit is a single logical unit when **one sentence describes the whole diff**. An "and" (or a comma list) in that description is a smell — it often signals more than one logical unit. Check whether the change should be split.

A commit is correct if you can revert it without affecting other intended changes. If reverting one change would also revert another, they should have been separate commits.

## How to plan

Before writing any code, identify the separate logical units of the request. Each becomes its own commit:

1. List the commits you will make
2. Implement and commit them one by one
3. Only push once all commits are ready

### Example

User asks: "Change the logo, update the subtitle, and remove the footer."

Your plan:

```
commit 1: replace diamond logo with Kaspa K mark
commit 2: rewrite subtitle to human message
commit 3: remove "Powered by" footer
```

Implement and commit each one in sequence.

## What counts as "one change"

| One commit | Not one commit |
|------------|----------------|
| Rename a CSS class | Rename a CSS class AND change button colors |
| Add a new feature | Add a feature AND fix an unrelated bug |
| Remove dead code | Remove dead code AND rewrite error messages |
| Change copy in one place | Change copy in multiple unrelated places |
| Refactor a function | Refactor AND add a new function with different purpose |

## Working across files

A single logical change often touches multiple files (e.g., add a button in HTML, style it in CSS, wire it in JS). That is fine — it is still one commit if it serves one purpose.

## The commit message

```
<type>: <what changed>
```

The message describes the code change. An "and" in the message is a smell — it often signals more than one logical unit; check before committing.

```
✗ refactor: remove door and transfer flows     ← smells like two units
✓ refactor: remove door flow
✓ refactor: remove transfer flow
```

Keep the message short.

## Before committing

Check:

1. **One sentence describes all the diffs.** An "and" is a smell — check whether the change is more than one logical unit.
2. **No leftover debug code**, console.logs, or commented-out blocks.
3. **No unrelated formatting or whitespace** mixed in.
4. **The commit message describes the code change.** Never write "fix typo" if you also refactored something.

## Before pushing

Un-pushed commits are a draft. Rewriting them — rebase, reset, amend, squash, cherry-pick — is expected and safe. Only pushed history is immutable; never rewrite commits others may already have.

Clean the draft so it reads as the final result, not the diary of how you got there. Look for, and fix:

- **Fixups** — a commit that only corrects or removes what an earlier commit added belongs inside that earlier commit.
- **Dev-process steps** — a feature built in several moves ("add X", then "adjust X") should read as one finished unit; collapse the steps.
- **Dead ends** — an abandoned experiment is dropped entirely, not left behind as an add-then-remove pair.
- **Bundled units** — split a commit whose message has an "and" or whose diff serves more than one purpose.
- **Unrelated churn** — formatting, whitespace, or renames that do not belong to the change; strip them out.
- **Linear history** — rebase onto the latest upstream so the push is a fast-forward.

Procedure:

1. Keep a recovery point — note the old tip or leave a temporary branch.
2. Rewrite unpushed commits only.
3. Confirm the rewritten tree equals the old tree except for the intended removals (`git diff <recovery-point>` shows nothing unexpected).
4. Re-run the tests on the rewritten tip.
5. Push, then delete the temporary branches.

The test for a clean tree: a reviewer could have written each commit deliberately, with no trace of the path you took to reach it.