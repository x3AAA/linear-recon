# Access: CLI

Linear ships no first-party CLI. This branch exists for a third-party or in-house wrapper — a script, a Makefile target, a company tool — and it works only once someone records what that tool's commands actually are.

So this doc is a form, not a manual. At setup, run each command against a real team, confirm the output shape, and write the working invocations into `docs/agents/linear-recon.md`.

## What the config must record

```markdown
## Access: CLI

**Tool:** <name and version>
**Auth:** <how the tool gets its credential>
**Output:** <json | text>

| Operation | Command |
|---|---|
| prove access, resolve team | |
| resolve state mapping | |
| pull issues incl. completed, cancelled, archived | |
| read one issue | |
| comment | |
| change state | |
| archive | |
| create with parent and label | |
```

An operation with no command is a gap in the run, and it is stated at step 8 rather than worked around: a run that silently skips archiving reports a correlation it did not reach.

## Requirements a wrapper must meet

- **Structured output.** Verdicts are matched by parsing, and scraping a table drifts the moment the tool changes its formatting. A wrapper without a JSON mode is better replaced by the API branch.
- **Completed, cancelled, and archived issues are pullable.** A tool that only lists open issues cannot support the `DONE-FALSE` verdict, which is most of this skill's value.
- **Writes return the resulting state.** Step 10 reads every write back; a tool that returns only an exit code makes that check impossible, and the run reports its writes as unverified.

When the wrapper fails any of these, say so at step 1 and offer the API branch instead. A convenient tool that cannot prove its own writes is the wrong trade for an audit whose entire product is trust.
