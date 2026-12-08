# @vampgg/worker

## 1.0.0-beta.15

### Patch Changes

- Updated dependencies [165221f]
  - @vampgg/utils@1.0.0-beta.10

## 1.0.0-beta.14

### Minor Changes

- f0c8627: Report a lobby's state, and let runtime controls act on an evicted lobby.

  **`status()`.** `ECSDurableObject.status()` returns a `LobbyStatus` without waking the lobby. It reports `unset` before `setup`, `dormant` when no world is in memory (namespace, sockets, sessions, and the persisted tick override), and `loaded` (adding entity count, open shard roots, and `loadShard` subscriptions). `TickConfig` and `LobbyStatus` are exported.

  **Controls restore first.** `setTickInterval`, `pauseTick`, `resumeTick`, `loadShard`, and `unloadShard` now restore an evicted world before acting, as `stepTick` already did. Before, `loadShard` threw on an evicted lobby, and `pauseTick`, `resumeTick`, and `unloadShard` silently did nothing because a fresh isolate's fields were still defaults. Each now throws when the durable object was never set up.

  **Subscriptions survive a cold start.** `setup()` on an evicted lobby now wakes it the way a hibernation wake does, from its persisted seed, shard set, and `loadShard` subscriptions. Before, a player joining an evicted lobby re-bootstrapped it from scratch, which re-persisted the shard set as the lobby's own root and dropped every subscription; a later wake then saw the root as subscribed but never re-opened it, and `loadShard` skipped it. `loadShard` now re-opens a subscribed root whose shard is closed, which repairs state persisted by earlier versions. As documented for `setup`, the first connection's seed keeps configuring the context across eviction, not only across hibernation.

## 1.0.0-beta.13

### Minor Changes

- 700378d: Make transport- and logger-specific packages optional, and drop pino from game Workers.

  **`@vampgg/utils` (breaking).** `pino`, `websocket-ts`, and `webextension-polyfill` are optional peer dependencies. Install the one matching the entry point you import: `pino` for `pino-logger`, `websocket-ts` for `ws-channel`, `webextension-polyfill` for `extension-channel` and `extension-router`.

  **`@vampgg/worker`.** The default logger is a console `ContextLogger`, so a game Worker no longer bundles pino. Pass `logger` to keep structured pino output.

### Patch Changes

- Updated dependencies [700378d]
  - @vampgg/utils@1.0.0-beta.9

## 1.0.0-beta.12

### Major Changes

- 361df8c: Name a world's types instead of listing them, and make every write data-level.

  **Named world types (breaking).** `ECS`, every system and behavior type, and the worker types take one world type instead of six positional parameters:

  ```ts
  type World = DefineWorld<{
    entity: Entity;
    delta: EntityDelta;
    actions: Actions;
    state: Ctx;
  }>;
  const world = new ECS<World>(entities, mutate, ctx, options);
  createEntitySystem<World>(execute, query);
  createBehavior<World, typeof ActionTag.Heal>(ActionTag.Heal, handler, query);
  ```

  `DefineWorld` fills defaults for omitted keys. `ECSDurableObject<G, Env>`, `RPCContext<G>`, `ECSRuntimeConfiguration<G>`, and `defineECSRuntime<G>` take a `GameTypes` (a world plus `session`; see `DefineGame`). Generated code exports `GameWorld<State, Args>` and `GameServerTypes<Session, State, Args>`; `GameECS`, `GameContext`, and the `createGame*` helpers keep their parameters. A bare `new ECS(...)` no longer infers entity and delta types from its arguments, so name the world. `createArchetypeSystem` drops its unused `ReturnArguments` parameter, and world state is constrained to `object`.

  **Data-level writes (breaking).** `createEntity`, `addComponent`, `removeComponent`, `transformEntity`, `deleteEntity`, `executeEventSystems`, and `rebuildBehaviorCache` are gone. They changed archetype membership without the entity's data, so queries, the store, snapshots, and replicas disagreed. Use `insert`, `put`, `replace`, `removeComponents`, `delete(id)`, `addTag`, and `removeTag`. `systems`, `behaviors`, and `entityArchetype` are read-only views, and `behaviorsFor(id, tag)` reports what `act` would run.

  - `put(id, delta)` returns the entity after the change. `undefined` keys are ignored and the `mutating` flag is removed; use `removeComponents(id, ...names)`. A removal is recorded as a snapshot Insert, since an encoded delta cannot carry it.
  - `delete` takes an id.
  - `addTag`/`removeTag` change the entity's `tags` data, not just its archetype.
  - `parent(id, child)` sets the child's `parent` too, detaching it from any previous parent; `unparent` clears it. `actWithBubbling` now reaches parents linked this way.

  **Worker.**

  - `writeEntityInsert` treats an entity as a full snapshot and deletes fields it no longer has.
  - Remote changes replay through `ECS.replace`.
  - An alarm that calls `stepTick` on a DO evicted with no players connected now restores the world first instead of hanging.

### Patch Changes

- Updated dependencies [361df8c]
  - @vampgg/ecs@1.0.0-beta.8

## 1.0.0-beta.11

### Minor Changes

- 0f6f633: Second round of fixes from the source audit: scope atomicity, query semantics, RPC error handling, reconnects, interest transitions, and hot-path cost.

  **`@vampgg/ecs`**

  - An aborted scope restores archetype membership for every entity it touched.
  - Reads inside a scope see staged updates to pre-existing entities, including a parent scope's.
  - `act()` runs behaviors for an entity inserted earlier in the same scope.
  - `insert()` with an existing id replaces the entity. `put(id, { x: undefined })` without `mutating` no longer adds component `x`.
  - Unsubscribe functions are idempotent. Registering a query that is already registered with another world throws.
  - `or()` ORs the whole sub-query. `none()`/`noneTag()` exclude only archetypes holding every listed id, as documented.
  - An entity system runs once per update over a snapshot of its matches. A throwing deferred action runs once.
  - Breaking: an `EventSystem` receives only the ids that changed, not every match. `subscribe(system, true)` still emits every match once.
  - `registerBehavior` returns an unsubscribe function. The error classes are exported.

  **`@vampgg/utils`**

  - Error frames always carry the request's `messageId`. Over WebSocket, failed calls previously hung.
  - Non-Tempo error messages are masked unless `transmitInternalErrors` is set.
  - Client- and duplex-stream continuation frames no longer each send a reply or start a second pump.
  - `TempoWSChannel` survives a dropped connection: in-flight calls and streams fail, and the next call reconnects. Oversized frames fail in-flight work instead of being dropped silently.

  **`@vampgg/worker`**

  - `saveSession` keeps framework-owned `__vamp:` attachment keys.
  - Reserved close codes are never echoed. An oversized frame closes the socket with 1009. Framed errors echo the request's `messageId`.
  - Interest observers with a `canSee` policy send an Insert when an entity enters view and a Delete when it leaves, including when the viewer moves. The `observe` stream always opens with a snapshot frame.
  - A commit broadcast to many sockets is encoded once.
  - The `logger` option is honored. `document` is deprecated.

  **`@vampgg/solid`**

  - `GameProvider` treats the first frame of each stream as an authoritative snapshot (`snapshotOnConnect`, default `true`), removing entities deleted while disconnected.
  - Components sharing a hoisted query builder share one tracked query.

  **`@vampgg/cli`**

  - An unlisted custom component is an additive counter only when every field is numeric; otherwise it replaces.

### Patch Changes

- Updated dependencies [0f6f633]
  - @vampgg/ecs@1.0.0-beta.7
  - @vampgg/utils@1.0.0-beta.8

## 1.0.0-beta.10

### Minor Changes

- 2b7ad76: Fix silent data loss in mutation scopes, Yjs persistence, and stream teardown.

  **`@vampgg/ecs`**

  - Two updates to one entity in a scope now both commit. `MutationScope` passed `accumulateDelta` its arguments in reverse and dropped the return value, so every update after the first was lost. The contract is now documented on `AccumulateDeltaFn`: fold the newer `from` into the accumulated `to` and return the result. The scope owns its accumulated delta, so the caller's delta object is never mutated.
  - Overlapping `withScope` calls (for example two RPCs awaiting I/O) no longer corrupt the world. A scope opened while another is active joins it as a child. The parent waits for its children before committing, so writes are never lost and the active-scope slot never dangles. A child that throws discards its own writes, including any the parent made while the child held the slot.
  - A mutation made outside any scope while a flush handler is installed now commits immediately as a one-entry batch. Previously it went into a scope nothing ever committed.
  - Breaking: the flush handler receives the committing scope as a second argument (`FlushHandler<E, D>`), and gets `undefined` for an out-of-scope commit.
  - `put` on an unknown id inserts under that id, and an empty-string id on `insert` generates a fresh one. Previously both landed on the id `""` and overwrote each other.
  - New `replace(id, entity)`. `applyMutations` uses it for an Insert of an existing entity: archetype membership follows the snapshot, and no delete/create lifecycle systems fire.

  **`@vampgg/worker`**

  - Local updates now write the merged component values to the shard doc. Previously the raw relative delta was written, persisting `{ points: -3 }` in place of a health pool.
  - A remote change is broadcast to clients as a snapshot Insert rather than as an additive Update of the whole entity, which double-applied every pool on replicas.
  - A remote delete removes the entity from the working store, and shard eviction no longer risks writing a delete upstream.
  - `observe` streams end on a client cancel or a socket close through the router's abort signal.

  **`@vampgg/utils`**

  - Breaking: `TempoWsRouter.closeConnection(ws)` takes the closing socket and is synchronous. Stream state is now per connection, so one socket closing (or sending CANCELLED for another socket's message id) no longer touches other sockets' streams. Teardown aborts streams instead of awaiting `generator.return()`, which deadlocked behind a parked `next()`.
  - New `streamAbortSignal(context)`. A server-stream handler parked on an external source listens on it to end when the client cancels or disconnects.
  - `AsyncQueue` now runs its dispose callback when the producer closes or fails the queue while the consumer is parked. Previously the subscriber's cleanup never ran on that path.

  **`@vampgg/cli`**

  - Generated `materializeDelta` leaves fields absent from both the delta and the base `undefined`. Previously every field was defaulted, so a materialized entity carried every component and matched every query. Re-run `vamp generate`.

### Patch Changes

- Updated dependencies [2b7ad76]
  - @vampgg/ecs@1.0.0-beta.6
  - @vampgg/utils@1.0.0-beta.7

## 1.0.0-beta.9

### Patch Changes

- Updated dependencies [1d169c2]
- Updated dependencies [307db8a]
- Updated dependencies [c76ae42]
  - @vampgg/ecs@1.0.0-beta.5
  - @vampgg/utils@1.0.0-beta.6

## 1.0.0-beta.8

### Patch Changes

- Updated dependencies [bf63dd7]
  - @vampgg/utils@1.0.0-beta.5

## 1.0.0-beta.7

### Minor Changes

- aeb47f5: Add entity **write** methods to `ECSStorage`, so apps mutate a shard from inside the provider DO instead of hand-rolling a client-side read-modify-write against `getYDoc`/`update`.

  Until now `ECSStorage` exposed only reads (`entity(id)`, `entities()`); the sole write path was the raw `YStreamProvider.update(syncFramedBytes)` RPC. A front worker that wanted to author an entity therefore had to pull the entire shard doc over RPC, mutate a throwaway `Y.Doc`, wrap the diff in the `MESSAGE_SYNC (0)` sync-protocol envelope, and push it back — re-implementing vamp's CRDT layout (`__vamp:entities`, `id → Y.Map` of components) and transferring the whole world on every write.

  These methods run the mutation against the authoritative `doc` (O(change), not O(world)); the surrounding `doc.transact()` fires the base provider's `update` observer, which persists and broadcasts to every subscriber automatically — the same path `update()`/`compact()` already rely on. They reuse the existing internal `entity-doc` helpers (`writeEntityInsert`/`removeEntity`/`writeUpdate`) and mirror the `entity`/`entities` read side.

  - `putEntity(entity): E` — insert-or-update one entity. Requires a non-empty string `entity.id` (the map key; never stored as a component). Returns the input record.
  - `removeEntity(id): boolean` — delete one entity, returning whether it existed. Collapses the previous two-round-trip "check then delete" (`entity(id)` + a mutation) into one RPC; a no-op delete skips the transact entirely, so subscribers never see an empty update.
  - `updateEntity(id, delta): boolean` — apply a partial component delta (defined values set keys, `undefined` deletes them), returning whether the entity existed. No-op on a missing entity.
  - `putEntities(entities[]): E[]` — insert-or-update many in a single transaction (one `update` event → one persist + one broadcast) for bulk seeding. Validated up front so a bad record aborts before any partial write.
  - `removeEntities(ids[]): number` — delete many in one transaction, returning the count actually removed; absent ids are skipped and the transact runs only if at least one was present.

## 1.0.0-beta.6

### Patch Changes

- Updated dependencies [637791d]
  - @vampgg/utils@1.0.0-beta.4

## 1.0.0-beta.5

### Minor Changes

- e7a44a6: Add an explicit shard-subscription API and a bulk entity read to the durable-object surface, so apps can build "get character" / "load character" flows.

  - `ECSStorage.entities(): E[]` — bulk-read every entity in a shard's authoritative doc. A provider DO is per-root, so this is exactly the set sharing a shard key (e.g. all entities of one `character/<id>`), backing a lobby-free "get character" read. Synchronous, mirroring `entity(id)`; the doc is already hydrated by the provider's `blockConcurrencyWhile(onStart)` before any stub call runs.
  - `ECSDurableObject.loadShard(root)` / `unloadShard(root)` — explicitly subscribe a running lobby to a shard (e.g. a player's `character/*`), importing its entities into the ECS world for systems/behaviors **without re-persisting them**. It rides the existing `syncOnce` → `_onShardSynced` hydrate path (applied under `REMOTE_ORIGIN`, which the write-forwarder never forwards back), so the provider stays the sole storage authority. This is the previously-unbuilt explicit subscribe driver — authoring an entity into a root was the only prior trigger. Subscriptions use single-pin OR-semantics: a shard stays pinned while it has entities **or** an explicit subscription, so a loaded shard survives entity-emptiness until `unloadShard` (mirroring the default root's lifetime pin). Persisted under `__vamp:subscribed` and restored on hibernation wake.

  Fixes: hibernation wake restored only the lobby's own default shard — additional roots (`character/*` etc.) were silently dropped, because `initialize()` re-persisted `__vamp:shards` down to the default root _before_ the wake path read it. The wake path now reads the persisted shard/subscription sets before `setup()` and re-persists the full restored set, so a re-created lobby correctly re-aggregates its multi-provider world.

## 1.0.0-beta.4

### Patch Changes

- Updated dependencies [646c805]
  - @vampgg/ecs@1.0.0-beta.4

## 1.0.0-beta.3

### Minor Changes

- dd15f12: Full-audit performance, leak, and API-surface pass.

  **worker**

  - Shard `release()` is now wired: per-root entity counts release a shard's pin when it becomes entity-empty (`_maybeReleaseShard`), the reap cycle tears it down after the grace period, and an entity re-appearing during grace re-pins it. Previously every root a lobby ever touched stayed subscribed (Y.Doc + sync client + observers) for the isolate's lifetime.
  - Legacy refcount/membership model removed from `entity-doc.ts` (`addRef`/`releaseRef`/`joinNamespace`/`leaveNamespace`/`writeInsert`/`writeDelete`/`reapOrphanedEntities`/`migrateLegacyNamespace` and the `__vamp:refs`/`__vamp:members:*` keys) — superseded by the sharded entity-set model. **Breaking** for anyone importing those helpers.
  - Scope-drain reconcile and component writes use `clonePlainValue` instead of `structuredClone` (~8× faster on entity-shaped data).
  - BILLING.md updated for the request-scoped tick model and y-durablestream 0.9 storage costs.

  **ecs**

  - New `clonePlainValue` export: fast deep clone for plain JSON-shaped entity data (+ `Uint8Array`).
  - `applyArrayDelta` switches to Set-based de-dup/removal past 32 elements (was O(n·m)); `accumulateArrayDelta` now de-dupes add/remove lists while coalescing.
  - `query()` documents its re-traversal cost and points to incremental alternatives.

  **rot**

  - `EventQueue` stores absolute times — advancing the clock no longer rekeys the whole heap (`MinHeap.shift` removed, **breaking** if you called it directly). O(log n) per tick instead of O(n).
  - `Dijkstra` uses a head-cursor queue and numeric cell keys (was `Array.shift()` + string keys per cell).
  - FOV ring walks are allocation-free (`_walkCircle`); `lighting` keys cells numerically end to end.
  - Curated exports: new root barrel (`@vampgg/rot`), internal subpaths removed (`MinHeap`, `util`, abstract bases, `map/features`) — **breaking** for deep imports of those; their public types re-export from the barrel. `DEFAULT_WIDTH`/`DEFAULT_HEIGHT` are `const` now; `Color.lerp`/`lerpHSL` aliases removed (use `interpolate`/`interpolateHSL`); the `RNG` class is exported for isolated instances.

  **utils**

  - Transport scaffolding deduplicated into shared internal cores (channels + routers) — public classes unchanged.
  - `Array.apply(null, bytes)` → `Array.from(bytes)` in the extension transport (RangeError on large frames).
  - `TempoExtensionRouterConfiguration` declares the `exposeTempo` field it reads (default stays `false`).
  - Dead exports removed: `DebugLogger`, `SystemError`/`ErrorTags`, `MemoryStorageStrategy`, `SyncStorageStrategy` (**breaking** if imported); `lodash-es` dependency dropped.

  **solid**

  - Entity store mirror uses `clonePlainValue` instead of `structuredClone` per changed entity per frame.

### Patch Changes

- Updated dependencies [dd15f12]
  - @vampgg/ecs@1.0.0-beta.3
  - @vampgg/utils@1.0.0-beta.3

## 1.0.0-beta.2

### Patch Changes

- bacbe16: Publish 1.0.0-beta.2 with npm provenance re-enabled now that the source repository is public. No runtime source changes.
- Updated dependencies [bacbe16]
  - @vampgg/ecs@1.0.0-beta.2
  - @vampgg/utils@1.0.0-beta.2

## 1.0.0-beta.1

### Patch Changes

- 046a351: Publish 1.0.0-beta.1: exercise the fixed CI/release pipeline (build-before-check, workspace bin linking, changeset-file fmt ignores, unit-only test gate, platform-stable codegen determinism, no-op-safe release commit). No runtime source changes.
- Updated dependencies [046a351]
  - @vampgg/ecs@1.0.0-beta.1
  - @vampgg/utils@1.0.0-beta.1

## 1.0.0-beta.0

### Major Changes

- 3961d4d: initial release

### Patch Changes

- Updated dependencies [3961d4d]
  - @vampgg/ecs@1.0.0-beta.0
  - @vampgg/utils@1.0.0-beta.0
