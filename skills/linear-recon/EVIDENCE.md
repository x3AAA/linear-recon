# Evidence

A verdict is worth exactly what its evidence is worth. This file defines what counts as proof, and the contract the **refuter** works to.

## Anchors

An anchor is the immutable address of a piece of evidence: a **commit SHA** plus a **name** — symbol, route, table, job, flag, or migration.

Anchors are written this way because a verdict recorded today gets re-read weeks later, after the files have moved. A SHA and a route name still resolve then; `src/api/orders.ts:142` does not.

```
7882a46 · POST /api/admin/transactions
34a4c69 · migration 046 revoke_authenticated_writes
1679317 · WSL2PaneManager.spawn
```

Line numbers, working-tree paths, and "the file I opened" are not anchors.

## What proves a surface exists

Existence is cheap to prove and easy to overclaim. Each surface type has a proof that beats a name match:

| Surface | Proof |
|---|---|
| Route or endpoint | the handler is registered on the router, not merely defined |
| Migration | the migration is present in the applied-migrations list, not only in the migrations folder |
| Scheduled job | the job is registered with a schedule, not only exported |
| Feature flag | the flag is read at a decision point, not only declared |
| Money or auth path | the guard runs on the path, and a test exercises the denial case |
| Public module | the export is consumed somewhere, or is the package's declared entry point |

A test that asserts on a string, a regex over source, or a snapshot of a file's contents proves the text exists. It does not prove the behaviour runs. Treat it as an anchor to check, never as proof on its own.

Half of that table cannot be settled inside the repository. Whether a migration is applied, whether a job is scheduled on the platform that runs it, whether a constraint is live — each is a fact about the running system, and the repo only records the intent to change it. Where step 1 established a read against the app's own datastore or deploy platform, the refuter uses it, and a verdict that needed such a check and did not run one is refuted. A repository is a record of what was written, not of what is true.

## The refuter contract

Every candidate verdict is handed to an independent refuter. The refuter is not asked whether the verdict looks right. It is asked to **destroy** it.

The refuter receives the issue, the candidate verdict, and the anchors — and nothing about who proposed them **or why**. Withholding the proposer's reasoning is what makes the pass adversarial rather than editorial: handed an argument, a refuter grades the argument; handed only a claim, it goes and looks. In practice the most valuable refutations are the ones where the proposer's *search* was wrong — a "no caller anywhere" that missed the caller, an anchor pointing at the wrong commit — and a refuter reading the proposer's confident paragraph will not find those.

It returns:

- `refuted: true|false`
- `reason` — one paragraph, citing what it read
- `downgrade_to` — the verdict the evidence actually supports, when it refutes

Rules the refuter works to:

- **Doubt resolves to refuted.** Evidence that leaves room for another reading has not proved its verdict.
- **Read the anchored code and its tests.** A verdict survives on behaviour, not on the presence of a name.
- **Judge the issue's described behaviour, not its title.** An issue titled "add rate limiting" is not satisfied by a config constant named `RATE_LIMIT`.
- **A `DONE-VERIFIED` candidate has the highest bar**, because closing an issue that is not done is the one action this audit takes that hides work.

## Fan-out

Each refutation runs in its own context. A refuter that also sees the other 200 issues starts pattern-matching across them instead of reading the one in front of it, and a run that dies at issue 180 has to start over rather than resume.

A refuter dispatched against access-control work — RLS policies, role guards, session revocation, grant cutovers — can be stopped by a model's own cyber safeguards, because reading hardening code closely looks a great deal like probing it. It reads as an infrastructure failure and it is not one. Re-dispatch the batch stating what is true: this is a defensive audit of the maintainer's own application, confirming that shipped hardening is present so that no issue is closed over work that never landed. Record which batches needed it, because a silently dropped batch is a silently unverified verdict.

## Recording

Every surviving verdict carries into the audit doc and the Linear comment: the verdict, the anchor the refuter checked, and the refuter's reason. A verdict whose reason cannot be stated in a sentence has not been established.
