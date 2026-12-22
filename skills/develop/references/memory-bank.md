# The memory bank (`ctx.memory`, `ctx.workspace`)

> Needs `@manykind-ai/agent-sdk` >= 6.0.0 and `@manykind-ai/testing` >= 5.0.0,
> which ship typed-only memory. The installed types in
> `node_modules/@manykind-ai/agent-sdk` are the reference for exact
> signatures; the concepts (types, packs, certification, views, measures) are
> on https://developers.manykind.ai/vaults/memory-bank.md (see
> [docs.md](../../workflows/references/docs.md) for how to read a page). This
> file holds only the build advice.

The memory bank is the vault's durable, privacy-classified store of
**typed records**. One rule shapes every API below:

```
workflow run ──writes──▶ its own cubby table (raw, transient)
                              │ read by
                              ▼
          analyzer (measured results) / harvester (statements)   ← curator connections
                              │ ctx.memory.propose / patch  (a certified type, status "live")
                              ▼
        bank: typed records ◀── readers: workflows, Bridge agents, ROC Ask
```

- **Typed only.** Every record is of a **certified type** that lives in a
  **pack bound to the record's scope**. A write of an undeclared type, a draft
  or retired type, or a type whose pack is not bound to the scope is refused.
  There is no free-form record.
- **People certify definitions, never records.** A person (the vault owner or
  an admin) certifies a type or a measure. Nobody accepts a record: it lands
  `live`.
- **Statuses are `live`, `superseded`, `retired`.** Reads return `live`
  unless `statuses` says otherwise.
- **There is no `domain`.** The scope is the permission boundary and the pack
  says what kind of thing a record is.
- **Prefer a cubby for work in progress.** Workflows write their own cubby; a
  curator turns those rows into records; readers use the records and never
  join back to a cubby.

## Which surface you use

| You are writing… | Use | Not |
|---|---|---|
| A workflow (or an agent doing work) | `ctx.cubby(alias)` for your own rows, or `ctx.workspace(alias)` to leave rows for a curator in another agent service | `ctx.memory.upsert`; a `remember` step unless the value really is a fact for the bank |
| A **harvester** (statements, findings, decisions) | `ctx.memory.propose(...)`, or `ctx.memory.patch(...)` for typed nodes and edges in one transaction | `ctx.memory.upsert` |
| An **analyzer** (counts, rates) | `propose` a record of a certified type, or let a **measure** compute it from the views | `proposeMetric` / `proposeObservation` (removed) |
| A **reader** | `ctx.memory.search` / `list` / `record` / `neighbours` / `query` / `describe`, or a `recall` step | reading a curator's cubby |

## First call: `describe()`

Types, packs and measures are the vault's, not yours: look them up before you
write or query.

```ts
const bank = await ctx.memory.describe();          // types (kind, key, props, edges, state, pack),
                                                   // measures, packs and the scopes they are bound to
const note = await ctx.memory.describe({ types: ["note"] });
```

**Name pack types and measures in full, `<pack>.<type>`** (`claims.case`,
`claims.visits`). Core types keep their short names (`note`, `person`,
`run`). `describe()` gives each type's short name as `local`; an older vault
omits it. Writes and definitions need the full name. Reads also take the short
name while it is unique; when two packs share it the answer is
`NAME_AMBIGUOUS`, which names the full names.

The `core` pack is in every vault and every scope: `note`, `person`, `run`,
`goal`, `outcome`, `document` and `document_section`. Other types are the
vault's own. If the type you need does not exist, say so in `design.md`.
Anyone who may write the bank can draft it (`ontology_define`, or `types` on
`patch`), but a draft takes no writes: a person (the vault owner or an admin)
must certify it (`ontology_certify`) before any agent can write records of it.
Certify, deprecate and retire need that person's signed request. They are not
on MCP and no agent can do them.

## Workflows: write your own cubby table

```ts
// a step or handler in the workflow: raw rows, in the workflow's own cubby
await ctx.cubby("reviews").exec(
  "INSERT INTO candidate_reviews(subject_key, run_id, score, decided_at) VALUES (?, ?, ?, ?)",
  [lead.key, runId, score, new Date().toISOString()],
);
```

Design the table so a curator can read it without guessing:
- **A stable subject key per row.** Never a display name.
- **`run_id`, the workflow version, and an `at` timestamp** on every row.
- **Signals as columns with a closed vocabulary.** Never free text.
- **Outcomes in an append-only table.** Never UPDATE the decision row.

**A curator in another agent service cannot read your service's cubby.** Write
the rows to the scope's shared workspace instead:

```ts
await ctx.workspace("outreach").exec("INSERT INTO touches(...) VALUES (...)", [...]);
// addresses <vault>/<scope>/_shared/outreach; scope defaults to ctx.self.scope
const rows = await ctx.workspace("outreach", { scope: "gtm" }).query("SELECT ...");
```

`ctx.workspace` has the same `query`/`exec` as `ctx.cubby`. Any agent
authorized in that scope may use it.

### The `remember` step

A workflow `remember` step writes a record straight into the bank.

- **`type` is required, a literal, and names a certified type.** A missing
  `type` is `remember-missing-type` at validation; an `=` expression for
  `type` is `remember-invalid`. `domain` and `createdAt` params are refused.
- **The default id is `<type>:<runId>.<nodeId>`.** Set `id` yourself when a
  rerun should update the same record.
- **Policy decides if it lands.** Under the `curators` write policy the bank
  refuses a workflow's write with 403. Under `allow` it lands `live` with no
  review. `mk build` warns on every `remember` and `relate` step
  (`memory-write-from-workflow`); the build still passes.
- **Default to the cubby plus a curator.** Use `remember` only for a small,
  deliberate fact whose type is already certified in a pack bound to the scope.

## Curators: `ctx.memory.propose`

```ts
import { sourceHash, isMemoryError } from "@manykind-ai/agent-sdk";

const res = await ctx.memory.propose({
  id: "note:hiring-icp",                      // <type>:<key>; the prefix must equal `type`
                                              // (a keyed pack type: see "Ids")
  type: "note",                               // a certified type in a pack bound to `scope`
  title: "Prefer candidates with shipped side projects",
  body: "Advanced 2x as often in cohort B (window ending 2026-11-01).",
  scope: "gtm",
  privacy: "internal",                        // required, never defaulted
  props: {
    source: "cubby:gtm/_shared/reviews",      // required on the type: what you read
    source_hash: sourceHash(inputRows),        // required on the type: fingerprint of the INPUTS
  },
  derivedFrom: ["document:hiring:handbook"],  // edges: this --derived_from--> each
});
// res.outcome: "written" | "updated" | "unchanged"; res.id
```

### What `propose` guarantees

- **It always writes a live record.** The input has no `status`. A curator
  never names one other than `live`.
- **Every type a curator proposes must declare `source` and `source_hash`
  props.** The vault has none built in. Without them the write fails
  `PROP_INVALID`. Ask for them when a type is drafted.
- **It updates in place, under the same id.** There are no `~n` revisions and
  no `supersedes` edge from `propose`:

  | The record is… | `propose` does | `outcome` |
  |---|---|---|
  | absent (or hidden from you) | writes it | `written` |
  | a knowledge record, `props.source_hash` changed | rewrites it | `updated` |
  | a knowledge record, same `source_hash` | nothing, **whatever the title or body say** | `unchanged` |
  | a thing already stored | adds only the props it lacked | `updated` or `unchanged` |
  | an event already stored | nothing: an event is written once | `unchanged` |

  An event is written once. A later edit through another record writer is a
  version of it (see "History").

  A curator keeps the stored record's scope, privacy and status.
- **A curator connection's (harvester or analyzer) write, `propose` or
  `patch`, only adds the props a stored thing lacks; it never overwrites a
  stored thing's props.** A thing whose fields change must be written by a
  connection without a curator role.
- **Reworded text over the same inputs never rewrites.** `source_hash` must
  fingerprint the inputs (the rows or evidence ids you read, and the config
  that shaped the claim), never the generated text. `sourceHash(x)` gives
  `sha256:<hex>` over canonical JSON with sorted keys, and throws a
  `TypeError` on values JSON would silently change (a `Map`, a `Set`,
  `NaN`/`Infinity`, a symbol, a bigint, a function, an invalid `Date`).
- **A curator never moves a status.** Superseding or retiring a record is not
  a `propose`; it is done by a person or the platform.
- **It reads every write back.** The bank answers a write the same way
  whether or not it kept it, so `propose` throws `MemoryError` with `code:
  "NOT_LANDED"` when the bank does not show the record or an edge. Never trust
  a write ack.
- **Who wrote it is not a prop.** The bank records `originRun` (`run:<jobId>`)
  and `writer` (`agent:<agentId>`) from your run's credentials. Read them with
  `include: ["provenance"]`.
- **Edges:** `derivedFrom[]`, `about[]` and `involves[]`, and only where the
  record's type declares them. `in` is the new record and `out` is the target.

### Ids

- **The shape is `<type>:<key>`.** The prefix must be the record's type; the
  SDK refuses a mismatch before sending (`INVALID`).
- **Scope is a column.** Read it from the record, never from the id. Company
  docs mirrored from the memory bank happen to put their scope in the key
  (`document:<scope>:<slug>`), so two scopes can hold the same path.
- **A keyed pack type has a derived id.** Compute it with
  `recordId(type, key)` from `@manykind-ai/agent-sdk`, or leave `id` out of
  `ctx.memory.propose` and the SDK derives it. A wrong id is refused:
  `INVALID` in the SDK, `RECORD_ID_MISMATCH` from the vault. Send a key number
  above 2^53 as a string. Core `note` and `document` ids stay the writer's;
  `recordId` throws for core types other than `person` and `run`.
- **Some types are not a curator's to write.** `propose` refuses `run`,
  `outcome` and `person`, and `domain`, which is only a reserved name now. The bank itself answers `PLATFORM_RESERVED`
  to a `run:` id or run edge, and `OWNER_RESERVED` (403) to a `person` record,
  which is the vault owner's. The SDK raises that as `code: "WRITE_REFUSED"`
  with `serverCode: "OWNER_RESERVED"`. `metric` and `obs` are reserved names: no record
  carries those ids.
- **Helpers:** `parseRecordId`, `recordId`, `sourceHash`, exported from
  `@manykind-ai/agent-sdk`.

### `patch`: typed nodes and edges in one transaction

```ts
await ctx.memory.patch({
  scope: "gtm", privacy: "internal",
  patch: {
    // "account" is a placeholder: use a certified type from describe(), with its key props
    nodes: [{ ref: "a", type: "account", key: { ref: "acme" }, props: { name: "Acme" } }],
    edges: [/* { from: "a", type: "<declared edge>", to: { ref } or { type, key } } */],
  },
  expectedVersion: bank.version,       // from describe(); a stale value throws ONTOLOGY_STALE
});
```

All nodes and edges land, or none. Every node's type must be certified and
admitted in the scope. A patch that drafts a type and writes nodes of it in the
same call is refused: certify first, then write. From a curator connection
(harvester or analyzer), a node naming a stored thing only adds the props it
lacks and never overwrites one; write changing fields from a connection
without a curator role. `MemoryPatchNode` and `MemoryPatchEdge` in the installed types give the shapes.

## Numbers: measures replace metrics

`proposeMetric`, `proposeObservation`, `metric` and `metrics` are gone. A
count or rate is a **measure**: an agreed aggregation a person certifies,
read from the type views.

```ts
const bank = await ctx.memory.describe();            // the measures and their dimensions
const { rows, truncated } = await ctx.memory.query(
  'SELECT stage, COUNT(*) AS n FROM "claims.case" WHERE scope = :scope GROUP BY stage',
  { scope: "gtm" },
);
```

- **`query` takes one read-only `SELECT` over the views,** values bound as
  `:name`, and resolves `{ rows, truncated }`: one object per row, keyed by
  column. `truncated: true` means the row cap cut the answer.
  It sees only what the asking person may see. Name the type,
  never a table, and quote a pack type's full name: `FROM "claims.case"`. An
  unquoted `claims.case` is refused. The short name (`FROM case`, or `"case"`
  when it is a keyword) works while it is unique, else `NAME_AMBIGUOUS`.
  `<type>_history` holds superseded and retired rows. Use `describe()` for
  the view columns.
- **Measures are read by name in ROC, dashboards and views; in code, compute
  with SQL through `query`.**
- **To store a statement derived from numbers** ("segment X converts 2x
  better"), `propose` it with `derivedFrom` pointing at the evidence. The
  number stays in the views.
- **A `recall` step returns records, not numbers.** Compute with `query` in a
  code step.

## History

Every change to a record's props, title, body, status, scope or privacy is
kept as a version. Read the versions through `query`:

- `"<type>_versions"`: every version of every record of the type, with
  `valid_from` and `valid_to` (`NULL` on the current one).
- `"<type>__<edge>_versions"`: every version of every edge of that name, with
  `from_id`, `to_id`, `valid_from` and `valid_to`.

As of a time `:t`, and always filter on `id` (or `from_id` on an edge):

```sql
SELECT id, title FROM "claims.case_versions"
WHERE id = :id AND valid_from <= :t AND (valid_to IS NULL OR valid_to > :t)
```

Quote the whole view name, as above. **A delete erases history:** deleting a
record deletes its versions and its edges' history. You see only the
versions you may see, so a hidden one shows as a gap.

Only the vault owner can run `memory_verify {type}`. It is REST only; admins
and the service key get `403 NOT_VAULT_OWNER`. It counts where a type's table
and its versions differ and returns no ids or content.

## Readers

```ts
const hits = await ctx.memory.search("pricing objection", {
  types: ["note"], limit: 10, include: ["props"],
});                                      // live records; props need exactly one type
const page = await ctx.memory.list({ types: ["note"] });    // newest first, page.cursor
const rec = await ctx.memory.record("note:hiring-icp");     // one typed record or null; ANY status
if (rec?.status === "live") { /* act on it */ }
```

- **Default: live records only.** Pass `statuses` only to show superseded or
  retired items, labelled as such.
- **`record(id)` and `neighbours(id)` return any status.** Check `status` before
  acting on a record you reached by id or by edge.
- **`include: ["props"]` needs exactly one entry in `types`.** So does a
  person filter (`actor`, `initiator`, `person`) on `list`. For many types at
  once, read each record with `record(id)`.
- **Other `include` values:** `body` (cut to `bodyChars`), `created_at` (not
  on `search`), `updated_at`, `provenance`.
- **Read narrowly, then use what you read.** Targeted reads draw `used` edges
  from your run to the records; that is how reuse is measured. Cite the ids
  you used in your output and cubby rows.
- **Workflow `recall` step:** `match`, `types`, `statuses` (default live),
  `include`, `idPrefix`, `limit`, `bodies`, `maxBodyChars`, `into`. With
  `match` it searches; with only filters it lists, newest first; with neither
  it reads nothing. A `domain` or `domains` param is `recall-invalid`.

### Errors

Every `ctx.memory` method throws `MemoryError` (`err.code`). Branch on the
code, and read the installed `MemoryErrorCode` type for the full list.

| `err.code` | Meaning | What to do |
|---|---|---|
| `INVALID` | refused before any request (bad id, missing `source_hash`, bad status, bad privacy…) | fix the input |
| `TYPE_UNDECLARED` / `TYPE_NOT_CERTIFIED` / `PACK_NOT_BOUND` | the type is unknown, a draft or retired, or its pack is not bound to the scope | `describe()`; ask a person to define, certify or bind it |
| `PROP_INVALID` / `EDGE_UNDECLARED` | a prop or edge the type does not declare, a required prop missing, or a wrong value | fix the input to match `describe()` |
| `ONTOLOGY_STALE` | the ontology changed under the write; nothing was written | `describe()` again, merge, retry |
| `NOT_LANDED` | acked but not kept (`err.current` is what the bank shows) | check the scope, the privacy against the run initiator's ceiling, and that every edge's far end exists and is visible: link only to records already in the bank |
| `WRITE_REFUSED` | 403 from a policy or role rule, privacy above the ceiling (`err.serverCode === "PRIVACY_ABOVE_CEILING"`), or a `person` record, which is the vault owner's (`err.serverCode === "OWNER_RESERVED"`) | change the connection's role, classify the record at most as high as the initiator's ceiling, or leave `person` records to the owner |
| `SCOPE_DENIED` | the scope is not one your connection writes | write to a scope the connection holds |
| `PLATFORM_RESERVED` | a `run:` id, run edge or run metric: the platform's | don't write it |
| `NO_INITIATOR` | the run has no initiator, so no ceiling (Slack or webhook runs can be like this) | run from an event a person published, or a schedule |
| `BAD_REQUEST` / `HTTP` | 400 / anything else | read `err.message` |

## Testing (`@manykind-ai/testing`)

- **Every `testPlatform` has its own fake bank,** `p.memory`. It refuses what
  the vault refuses, with the same `MemoryError` codes.
- **Declare your types.** An undeclared type fails, so pass them in.
  `types` are certified in a pack bound to every scope; `packs` binds others
  to named scopes.
- **Its default policy is `curators`,** so a workflow's write fails as it
  would on a real vault.

```ts
const p = testPlatform({
  agents: { harvester: { source: Harvester } },
  memory: {
    types: [/* the certified types your agents write, with source and source_hash props */],
    connections: { harvester: { role: "harvester" } },  // or { policy: "allow" }
  },
});
p.memory.seed({ id: "note:seed", type: "note", title: "Seeded", scope: "gtm", privacy: "internal", status: "live" });
// …dispatch…
expect(p.memory.records.get("note:hiring-icp")?.status).toBe("live");
p.memory.setStatus("note:seed", "retired");
```

- **Seeding:** `seed(...)` files a record as a person. `setStatus(id, status)`
  moves it to `live`, `superseded` or `retired`.
- **Connections:** `memory.connection` sets the default; `memory.connections[agentId]`
  sets one agent's `scopes`, `ceiling`, `role` or `initiator`. The default
  reaches every scope at ceiling `restricted`, with no role.
- **`describe`, `query` and `patch` work against the fake bank.** `query`
  takes a documented `SELECT` subset (one type view or its `_history`, simple
  `WHERE`, `ORDER BY`, `LIMIT`); anything else is a 400, so verify a complex
  query against a real vault.
- **The outage path:** `memory.failRead` makes the bank's reads fail.
- **A single agent:** `testAgent(Agent, { memory: {} })` gives it a bank.
  Without `memory`, every `ctx.memory` call throws.
- **Assertions:** `p.memory.records`, `p.memory.relations`,
  `p.memory.props(id)`, `p.memory.typed` and `p.memory.requests` (every door
  call, with its body).
