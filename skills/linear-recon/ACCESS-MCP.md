# Access: MCP

Linear's MCP server, reached through whatever client is running this skill. The convenient branch, with one gap worth knowing before you pick it.

## Resolving tool names

Tool names are prefixed by the client and vary between them. List the available tools and bind these operations to the concrete names once, at the start of the run:

| Operation | Typical tool |
|---|---|
| prove access, resolve team | `list_teams` |
| resolve state mapping | `list_issue_statuses` |
| pull issues | `list_issues` |
| read one issue | `get_issue` |
| comment | `create_comment` |
| change state | `update_issue` |
| create | `create_issue` |

An operation with no matching tool is reported at step 1, before the run spends anything.

## The archive gap

The MCP server may expose no archive operation. When it does not, the run has two honest paths, and the choice belongs to the maintainer at step 8:

- **Represent the archive in-band** — set the issue to the mapped cancelled state and apply the `archived-by-audit` label. The issue leaves the working board and carries its reason, but stays visible in queries.
- **Hand the archives to the API branch** — do everything else over MCP, and run the archive mutations against the GraphQL endpoint from [ACCESS-API.md](ACCESS-API.md).

Whichever is chosen is recorded in the config so later runs behave the same way, and the audit doc states which representation it used.

## Pulling completely

`list_issues` filters and paginates. Two settings decide whether the pull is honest:

- **Include completed and cancelled.** A filter that returns only open issues cannot see a `DONE-FALSE`, which is the verdict most worth finding.
- **Follow pagination to exhaustion.** A first page of 50 on a 200-issue team produces a confident, wrong correlation figure. Step 3's completion criterion is the pulled count matching Linear's own count for the same filter, and that check exists for this failure.

## Writes

Every write returns the updated issue. Keep the returned identifier and state — step 10 reads them back rather than trusting that the call succeeded.

Where the client batches or queues MCP calls, apply the write pass in an order that leaves the workspace legible if it stops halfway: comments first, then state changes, then archives. A commented issue with an unchanged state is a readable outcome; an archived issue with no comment is not.
