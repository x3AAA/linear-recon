# Verdicts

Every issue in scope carries exactly one verdict. The verdict names the **drift** between the issue and the code, and it decides the action.

These are canonical names. The Linear state each maps to is recorded in `docs/agents/linear-recon.md` at setup, because workspaces name their states differently.

## The six

### `DONE-VERIFIED`

The issue is open, and the code it describes exists and is exercised.

**Evidence required:** an anchor (commit SHA plus symbol, route, table, or job name) that a refuter checked and could not refute.

**Action:** move to the mapped completed state, with an evidence comment.

### `DONE-FALSE`

The issue is marked complete, and the code it describes is absent or partial.

**Evidence required:** the search that came back empty, named by what was searched for — domain concept, route, table, symbol — not by which files were opened.

**Action:** reopen to the mapped in-progress or backlog state, with a comment stating what was expected and what was found. This verdict is the reason step 3 pulls completed and cancelled issues; a query that skips them cannot see it.

### `OPEN-VALID`

No code exists, and the issue still describes work someone intends to do. An owner, recent activity, a parent epic in flight, or a dependency on unfinished work all argue for intent.

**Evidence required:** the intent signal, named.

**Action:** none. The issue stays as it is. This verdict is the correct outcome for most of a healthy backlog.

### `OPEN-ORPHAN`

No code exists, and nothing argues the issue is still wanted — superseded by another issue, made obsolete by a shipped change, or untouched with no owner past the staleness bound in the config.

**Evidence required:** the superseding issue's identifier, the change that obsoleted it, or the last-touched date against the bound.

**Action:** archive, with a comment naming why, and a concept file under `docs/audits/archived/`. The concept file is what stops the next run's reverse sweep proposing the same work again.

### `CODE-NO-ISSUE`

A material surface or a shipped commit binds to no issue.

**Evidence required:** the anchor, and the archived-concepts check that came back clean.

**Action:** create an issue describing the behaviour that exists, with the anchor in an evidence comment rather than in the body.

### `PARTIAL`

Some of the issue's described behaviour exists and some does not. A parent whose children are split across verdicts is `PARTIAL` by definition.

**Evidence required:** both halves — the anchor for what shipped, and the named search that failed for what did not.

**Action:** keep open, comment with the split, and propose the remainder as a sub-issue when the missing half is independently deliverable.

`PARTIAL` describes an issue that is **open**. On an issue already in a completed state the same evidence is `DONE-FALSE` — see *State and verdict* below.

## State and verdict

Three verdicts describe an issue nobody has closed: `OPEN-VALID`, `OPEN-ORPHAN`, `PARTIAL`. Reaching one of them on an issue that sits in a **completed** state is not a contradiction to be argued about — `DONE-FALSE` is defined as *marked complete, and the code it describes is absent or partial*, which is exactly that. The verdict is `DONE-FALSE`, and the comment says which of the three the evidence actually showed.

The tell is the action. "Keep open" and "no change" are not things that can be done to a closed issue. A verdict whose action cannot be executed against the issue's current state is the wrong verdict.

Left unstated, this splits a run down the middle: some refuters apply the precedence rule, some report `PARTIAL` on a closed issue and leave the gate with a row that has no action.

## Issues that describe no code

Some issues can never carry an anchor because they were never code: a spike whose deliverable is a decision, an external gate waiting on somebody outside the team, a workspace-configuration chore, the onboarding issues Linear seeds every new team with. Every rule above pushes them toward `DONE-FALSE`, because the search for their surface always comes back empty.

Name them in the config — by label, by project, or by identifier — and they leave the run before step 4. What is left is a judgement for the maintainer, and the audit doc says how many were excluded and why. An audit that reopens *Get familiar with Linear* has found nothing; it has only proved that the issue contains no code, which was never in question.

## Rollup

Applied after every child holds a surviving verdict, never before.

- A parent reaches `DONE-VERIFIED` only when every child holds a surviving `DONE-VERIFIED`.
- One child in any other verdict pins the parent open, whatever the parent's own anchors show.
- A parent marked complete over an open child is `DONE-FALSE`, and the comment names the child.
- A childless parent is judged on its own anchors like any other issue.

## Precedence

An issue that fits two verdicts takes the one further down this list:

1. `OPEN-VALID`
2. `CODE-NO-ISSUE`
3. `PARTIAL`
4. `DONE-VERIFIED`
5. `OPEN-ORPHAN`
6. `DONE-FALSE`

The order runs from the cheapest outcome to the most consequential, so a tie resolves toward the verdict a human most needs to see.
