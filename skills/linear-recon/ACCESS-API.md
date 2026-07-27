# Access: GraphQL API

Linear's GraphQL endpoint. The most complete of the three branches — every operation this skill needs exists here, including archive.

**Endpoint:** `https://api.linear.app/graphql`
**Auth:** a personal API key goes in the `Authorization` header as-is. An OAuth token goes there as `Bearer <token>`.

Read the key from the environment. It is never written into the audit doc, a Linear comment, or the config file — the config records the **variable's name**, so a later run picks the same one.

That name matters more than it looks. A key is scoped to one workspace, and an environment that has accumulated several will happily authenticate with the wrong one: `viewer` returns a real user, and the team query returns an empty list. That is not "team not found", it is "wrong workspace", and the two are worth distinguishing out loud at step 1 rather than re-asking the access question. When the configured team comes back empty, try the other credentials in the environment before concluding anything.

## Identifiers

`ABC-123` is the human identifier. Mutations take the issue's **UUID**. Every query below returns both, so bind them once during the pull in step 3 rather than re-querying per write.

## Operations

**Prove access, and resolve the team** — the live read in step 1:

```graphql
query { teams(filter: { key: { eq: "ABC" } }) { nodes { id key name issues { pageInfo { hasNextPage } } } } }
```

**Resolve the state mapping** — run at setup, store the ids in the config:

```graphql
query { workflowStates(filter: { team: { key: { eq: "ABC" } } }) { nodes { id name type } } }
```

`type` is one of `backlog`, `unstarted`, `started`, `completed`, `canceled`. Map canonical verdicts against `type`, not against the display name, since names are workspace-local.

**Pull every issue** — paginate to exhaustion:

```graphql
query Issues($after: String) {
  issues(
    first: 100
    after: $after
    filter: { team: { key: { eq: "ABC" } } }
    includeArchived: true
  ) {
    nodes {
      id identifier title description updatedAt
      state { name type }
      parent { id identifier }
      children { nodes { identifier } }
      labels { nodes { name } }
      assignee { name }
    }
    pageInfo { hasNextPage endCursor }
  }
}
```

`includeArchived: true` matters. Completed and cancelled issues are returned by default, but Linear auto-archives old completed issues — and an archived false `Done` is exactly what the `DONE-FALSE` verdict exists to catch.

**Comment:**

```graphql
mutation { commentCreate(input: { issueId: "<uuid>", body: "<markdown>" }) { success comment { id } } }
```

**Change state:**

```graphql
mutation { issueUpdate(id: "<uuid>", input: { stateId: "<uuid>" }) { success issue { identifier state { name } } } }
```

The returned `state { name }` is the read-back for step 10.

**Archive:**

```graphql
mutation { issueArchive(id: "<uuid>") { success } }
```

### Archived issues are half-writable

An archived issue **accepts `issueUpdate`** — its state can still be corrected, and the mutation returns the new state with `archivedAt` unchanged. It **rejects `commentCreate`**, which fails with `Entity not found: Issue`. The same UUID, the same request shape, two different answers.

This is not a permissions problem and no error message hints at the cause, so it reads as a bad identifier and sends a run looking for a bug in its own UUID binding. Establish it once, early: probe both mutations against a single archived issue before planning a write pass, because the answer decides where the evidence for archived rows can go.

It also breaks step 9's ordering. Comments-before-archives assumes the comment lands while the issue is still reachable; a row that was *already* archived when the run began has no such window, and its evidence has to go in the audit doc instead. On a first run against a long-lived workspace that is not an edge case — Linear auto-archives completed issues, so most of what a `DONE-FALSE` sweep finds may already be out of reach.

**Create, with a parent:**

```graphql
mutation {
  issueCreate(input: {
    teamId: "<uuid>", title: "...", description: "<markdown>",
    parentId: "<uuid>", labelIds: ["<uuid>"]
  }) { success issue { id identifier } }
}
```

## Rate limits

Responses carry rate-limit headers. Read the remaining count as the run proceeds and pace the pull and the write pass against it. A run that trips the limit mid-write leaves the workspace half-changed, which is the one state worse than not starting.
