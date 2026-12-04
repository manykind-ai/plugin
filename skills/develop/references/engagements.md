# Agent code: engagements, events, lifecycle

A Manykind agent is one or more **engagements** — goal-bound code units. Each
engagement is a class **default-exported** from its own module, decorated with
`@Engagement(...)`. Event and lifecycle handlers are methods on that class. All
decorators come from `@manykind-ai/agent-sdk`; types are imported `type`-only.

## The default-exported class

```ts
import {
  Engagement,
  OnEvent,
  OnStart,
  OnClose,
  type Context,
  type Event,
} from "@manykind-ai/agent-sdk";

interface UserMessage { text: string }

@Engagement({
  id: "default",
  goal: "echo back any user message and persist to history",
})
export default class Echo {
  @OnStart
  async onStart(/* ctx: Context */) {
    console.info("started"); // plain logging → sandbox console; runtime captures it
  }

  @OnEvent("user_message")
  async onMessage(event: Event<UserMessage>, ctx: Context) {
    const now = Date.now();
    await ctx.cubby("history").exec(
      "INSERT INTO messages(id, text, ts) VALUES (?, ?, ?)",
      [now, event.payload.text, now],
    );
    await ctx.publish("ack", { text: `got: ${event.payload.text}` });
  }

  @OnClose
  async onClose(_ctx: Context, reason: string) {
    console.info("closing", { reason });
  }
}
```

`@Engagement({ id, goal })` is required to mark the class as an engagement (`id` is
its stable identifier within the agent; `goal` is human-readable intent). Classes
using only the method decorators are transitional.

## Decorators

| Decorator | Applies to | Purpose |
|-----------|-----------|---------|
| `@Engagement({id, goal})` | class | Marks the engagement; sets id + goal. |
| `@OnEvent("type")` | method | Handler for inbound events of that type. |
| `@OnStart` / `@OnStart()` | method | Lifecycle: called once before any events. |
| `@OnClose` / `@OnClose()` | method | Lifecycle: called on shutdown. |

`@OnStart`/`@OnClose` support both bare and factory (`()`) forms — both land the
same metadata. `@OnEvent` requires the call form with a string literal.

**Handler invocation signatures** (the runtime calls with a **fresh instance and
fresh `ctx` per call** — never store per-request state on `this`):

- Event: `method(event, ctx)`
- `@OnStart`: `method(ctx)`
- `@OnClose`: `method(ctx, reason)` — `reason` is a string, defaulting to
  `"closed_by_agent"`. Semantic values (`OnCloseReason`): `"revoked"`,
  `"idle_timeout"`, `"closed_by_agent"`, `"failed"`.

**Gotcha — duplicate `@OnEvent` for the same type:** first handler wins, a
`console.warn` fires at runtime, and build tooling errors. One handler per event
type per engagement.

## The `Event<P>` type

```ts
interface Event<P = unknown> {
  type: string;        // event type string, e.g. "user_message"
  payload: P;          // typed body
  timestamp: string;   // ISO-8601, assigned by the vault
  context?: string;    // stream context (conversation / partition key)
  role?: string;       // publisher role, e.g. "user" | "agent"
  eventId?: string;    // server-assigned id (UUID v7); may be absent inbound
}
```

The runtime hands the handler the **published event verbatim**, so read
`event.payload` (typed) and `event.timestamp` (a string — `Date.parse(...)` for
millis). There is no numeric `ts`; don't bind a missing field into a NOT NULL
cubby column — use `Date.now()` for a record time, as above.

Type the payload with your own interface: `Event<UserMessage>`, then read
`event.payload.text`.

## The `Context` (`ctx`)

`ctx` is the **Manykind-specific platform surface only**. Plain Web capabilities are NOT
mirrored — use sandbox globals directly: `console.*` for logging (runtime captures
it out-of-band) and `fetch` for HTTP. Do not expect `ctx.log`/`ctx.fetch`.

- `ctx.cubby(alias)` → `CubbyHandle` with `query(sql, params?)` and `exec(sql, params?)`
  (per-agent scoped SQLite-style storage; alias must be declared in `manykind.config.ts`).
- `ctx.models` → model handles keyed by manifest-declared alias. Each is a
  `ModelHandle` with `infer(input)` (single-shot) and `stream(input)` (async
  iterable). `mk typegen` fetches each declared model's spec and fills
  `KnownModels`, so **both the input and the output** of `infer`/`stream` are
  typed (e.g. `ModelHandle<GemmaInput, GemmaOutput>`) — not just the alias.
  Without typegen the handle falls back to an untyped `ModelHandle`, so run
  `mk typegen` after adding a model to get correct input/output types.
  ```ts
  const reply = await ctx.models.llm.infer({ prompt: event.payload.text });
  await ctx.publish("assistant_message", { text: reply.text });
  ```
  **Finding models:** browse the available models and copy a model's `ref` from
  **ROC** (there's no CLI command to list them). Paste it into `models` in
  `manykind.config.ts` — `models: { llm: "<ref-from-ROC>" }` — then run `mk typegen`.
- `ctx.memory` → the org memory bank.
  - **Readers:** `search(match, { types, domains, statuses, include, limit })`,
    `list({ types, domain, statuses, include, limit, cursor })` and
    `record(id)`. All return typed `MemoryRecord`s, **accepted by default**.
  - **Curators (harvester / analyzer connections only):** `propose(...)` and
    `proposeMetric(...)` / `proposeObservation(...)`. They always write
    proposed, read back, and throw `MemoryError` `NOT_LANDED` if a write
    didn't stick.
  - **Measured metrics:** `metric(id)` / `metrics({ domain })`, labelled
    "measured, not reviewed".
  - **Workflows don't write the bank.** They write their own cubby table.
  - Errors are `MemoryError` with a `code`. A 403 for privacy above the run
    initiator's ceiling is `WRITE_REFUSED` with `serverCode:
    "PRIVACY_ABOVE_CEILING"`.
  - Full guide: [memory-bank.md](./memory-bank.md).
- `ctx.workspace(alias, { scope? })` → the scope's shared `_shared` cubby
  (same `query`/`exec` as `ctx.cubby`). This is where a workflow leaves rows
  for a curator in another agent service. **Requires agent-sdk >= 5.13.**
- `ctx.publish(type, payload)` → publish an event (awaitable).
- `ctx.settings` → frozen `ConnectionSettings` the user supplied at connect time.
- `ctx.params` → frozen effective params (manifest ⊕ deployment ⊕ engagement,
  resolved by the platform).
- `ctx.close(reason?)` → ask the runtime to close this agent.

## Publishing later: timers

**Requires agent-sdk >= 5.15 and a vault with delayed events.** Elsewhere a
delayed publish throws; it is never sent as an immediate one. Check the
installed SDK's `PublishOptions` and `VaultHandle` types for the exact
options and limits.

An agent publishes an event later with `deliverAt` and `key` on
`ctx.vault.publish`. Use it for reminders, deadlines, follow-ups and retries
with a gap: the vault holds the event and delivers it to the agent, so no
process waits.

```ts
await ctx.vault.publish("reminder_due", { leadId }, {
  deliverAt: Date.now() + 24 * 60 * 60 * 1000, // epoch ms, at most 30 days ahead
  key: `reminder:${leadId}`,                    // names the timer within this agent
  runId,                                        // optional: the run it belongs to
});
await ctx.vault.cancel(`reminder:${leadId}`);   // { cancelled: boolean }
await ctx.vault.cancelRun(runId);               // { cancelled: number }
```

- **One timer per key.** Publishing again under the same `key` replaces the
  pending event. Build the key from what the timer is about (`reminder:<id>`),
  so a rerun replaces its timer instead of adding a second one.
- **Timers that belong to a run carry its `runId`.** `cancelRun` removes them
  all at once, the vault drops them when the run ends, and a run holds a
  limited number of pending timers. A timer with no `runId` lives until it
  fires or is cancelled.
- **At least once.** A timer can be delivered twice, and a cancel or replace
  doesn't stop a delivery already in flight. The handler should be safe to run
  twice: dedupe on `event.eventId` or `event.metadata.delayed.generation`, or
  check in a cubby whether the work is already done.
- **Workflows don't need this.** A workflow's own waits, deadlines, leases and
  step retries already schedule their wakes this way, under their run.
- **Tests:** `testPlatform` holds delayed events until `await platform.tick()`
  delivers the due ones (requires `@manykind-ai/testing` with the same
  release). Check its installed types for the options.

## String-literal rules for `@OnEvent` / `ctx.publish`

Event types are plain strings and must **match the schemas declared in
`manykind.config.ts`** (`eventSchemas` for inbound, publishable types). `mk typegen`
declaration-merges `KnownEventTypes`, so with typegen run you get autocompletion and
payload typing on both `@OnEvent("...")` and `ctx.publish("...", payload)`. Without
typegen, any string is accepted (untyped overload). Keep the literal in code exactly
equal to the manifest's type string.

## Single vs multi-engagement

**Single:** one file, one default-exported class (see `echo-agent`).

**Multi:** one file per engagement, each with its own default-exported class. Wire
them in `manykind.config.ts` and put the selection knobs **on each engagement** —
`priority` (lower wins), `weight` (split traffic within a tier), `limit`, and a
CEL `condition`:

```ts
// src/engagements/simple.ts
@Engagement({ id: "simple", goal: "give a short conversational reply" })
export default class Simple {
  @OnEvent("user_message")
  async onMessage(event: Event<UserMessage>, ctx: Context) { /* ... */ }
}
```

```ts
// manykind.config.ts
export default defineAgent({
  id: "multi-asst",
  engagements: [
    { id: "advanced", entry: "./src/engagements/advanced.ts", priority: 1, limit: { n: 10, per: "day" } },
    { id: "simple",   entry: "./src/engagements/simple.ts",   priority: 2 },
  ],
});
```

Equivalently, author the same knobs **on the class** with `@Condition` /
`@Priority` / `@Weight` / `@Limit` / `@Params` — `mk build` folds either form
into the manifest. The engagement `id` in the class decorator must match the
config entry's `id`. (A deployment can then override an engagement's
`priority`/`weight`/`limit` at deploy time.)
