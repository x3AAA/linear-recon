# linear-recon

An [Agent Skill](https://agentskills.io) that audits a repository against its Linear workspace and closes the **drift** between them.

Plain markdown, no runtime, no dependencies — it works in any harness that reads the `SKILL.md` format: Claude Code, Codex, Cursor, Amp, opencode, and anything else that loads skills from a directory. Nothing in it calls a vendor-specific tool.

You inherit a project. Linear says one thing, the code says another, and nobody can tell you which issues are real. This skill reads both, gives every issue a verdict backed by evidence that survived an adversarial check, and — after one approval gate — leaves a workspace you can plan from.

## What it does

Six verdicts, one per issue:

| Verdict | Meaning | Action |
|---|---|---|
| `DONE-VERIFIED` | open, code exists and runs | close |
| `DONE-FALSE` | marked done, code absent or partial | **reopen** |
| `OPEN-VALID` | no code, still wanted | leave alone |
| `OPEN-ORPHAN` | no code, nothing argues it's wanted | archive |
| `CODE-NO-ISSUE` | shipped surface, no ticket | create |
| `PARTIAL` | half shipped | keep open, split |

`DONE-FALSE` is the one most audits miss. An issue closed on a stand-up rather than on a commit reads identically to a real one, and it poisons every plan built on top of it.

## How it works

1. **Configure access** — MCP, CLI, or GraphQL API, proven with one live read before anything is spent
2. **Map the codebase** — a surface sweep (high recall) and a git-history sweep (high precision), deduped
3. **Pull the tracker** — including completed, cancelled, and archived issues
4. **Match** — explicit identifiers first, domain-vocabulary matching second
5. **Refute** — the mechanical checks resolve in one pass, then every remaining candidate faces an independent refuter tasked to destroy it; doubt resolves to "not done"
6. **Reverse sweep** — unticketed surfaces become proposals, checked against previously archived concepts
7. **Roll up** — a parent closes only when every child does
8. **Gate** — what the codebase *is*, then one table, one approval, row-level veto
9. **Apply** — re-pull and diff first, then write; every write carries an evidence comment with a commit SHA
10. **Read back** — re-query every write and confirm it landed, then commit the audit doc

Evidence is anchored to a **commit SHA plus a name** — never a file path or a line number, because a verdict you can't re-check in three weeks isn't evidence.

## Install

**Any harness** — the [skills installer](https://skills.sh) asks which agents to install to:

```bash
npx skills@latest add x3AAA/linear-recon
```

Run it from a directory you own. The installer creates a working directory beside the current one, so a shell sitting somewhere privileged — a Windows system directory, `/`, anywhere root-owned — fails with a permission error before it reaches your skills folder. `cd` somewhere ordinary first, or install by hand.

**By hand** — copy the skill folder into whichever directory your harness reads:

```bash
git clone https://github.com/x3AAA/linear-recon /tmp/linear-recon
cp -r /tmp/linear-recon/skills/linear-recon ~/.agents/skills/   # Codex and other Agent Skills harnesses
cp -r /tmp/linear-recon/skills/linear-recon ~/.claude/skills/   # Claude Code
```

**As a Claude Code plugin**, if you'd rather subscribe than copy:

```
/plugin marketplace add x3AAA/linear-recon
/plugin install linear-recon@x3aaa
```

Then invoke it however your harness invokes skills — `/linear-recon` in most, or just ask for it by name.

### A note on invocation

The frontmatter carries `disable-model-invocation: true`. Harnesses that honour it keep the skill user-invoked, so it costs nothing in context until you call it. Harnesses that ignore unknown frontmatter fall back to treating the description as a trigger — which is why the description is written to read equally well as a human summary and a model trigger. Either way the skill behaves the same once it runs.

## Layout

```
skills/linear-recon/
├── SKILL.md           steps 1-10
├── VERDICTS.md        the six verdicts, rollup, precedence
├── EVIDENCE.md        anchors, per-surface proof bar, refuter contract
├── REPORT-FORMAT.md   comment, archived-concept, audit-doc templates
├── ACCESS-MCP.md  ┐
├── ACCESS-CLI.md  ├── one is read per run, chosen at step 1
└── ACCESS-API.md  ┘
```

`SKILL.md` holds only the steps. Everything else sits behind a pointer and loads when a step reaches for it.

First run in a repo writes `docs/agents/linear-recon.md` (access method, team, project filter, verdict→state mapping, excluded paths). Later runs read it.

## What it leaves behind

- `docs/audits/YYYY-MM-DD-linear-recon.md` — verdict table, evidence, actions applied and vetoed, and an honest list of what still blocks 100% correlation. The next run reads it as a baseline.
- `docs/audits/archived/<concept>.md` — one file per archived concept, so the next run doesn't propose the same dead work again.
- A comment on every touched issue, opening with a line stating it was AI-generated during an audit.

## Before your first run on a workspace

The step-8 table is the whole safety model — read it before approving, because everything after it writes to Linear. Two access branches have known limits worth knowing up front: the MCP branch may expose no archive operation, and the CLI branch is only as good as the wrapper you point it at. Both are documented in their access docs, and both surface at step 1 rather than mid-run.

A first run against a backlog nobody has audited is the expensive one, and it is worth deciding two things before starting rather than halfway through:

- **Which mode.** `reconcile` moves each issue to the state its verdict earned. `fresh-start` buries the history wholesale, leaves the forward backlog alone, and re-expresses the real remainder as new issues instead of reopening old ones — which is usually right when the old descriptions were backfilled and no longer describe the code.
- **A refutation budget.** Refutation is most of the cost and it scales with the backlog, not with anything you chose. Set a ceiling in the config; the gate reports the spend against it.

Expect the completed layer to be mostly true. The interesting number a first run produces is not how many issues were wrong but what share of "done" survived an adversarial check — and on a real codebase that share is high. An audit that reports only the drift has told you half the story.

Issues and PRs welcome, particularly from anyone who runs it on a large team and finds where the matching gets it wrong.

## Design

The skill's structure follows [Matt Pocock's `writing-great-skills`](https://github.com/mattpocock/skills) — user invocation to avoid context load, progressive disclosure of reference behind pointers, a leading word (*drift*) doing the work of a paragraph, and a checkable, exhaustive completion criterion on every step.

Nothing in the steps names a vendor tool. Step 5 asks for one context per refutation and gives the sequential fallback for harnesses without subagents; step 1 picks between MCP, a CLI, and the GraphQL API, and MCP is an open protocol rather than one vendor's. Portability here is a property of the writing, not of a shim.

## License

MIT
