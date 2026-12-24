# Architecture decision 001 · One authoritative browser world

[Source review](01-source-review.md) · [Contract](03-browser-contract.md) · [Validation](04-validation.md)

**Status** — Proposed for a first prototype. No implementation or deployment is implied.

## Decision

Use a small independent web application. Let the server decide which moves are legal and what state persists. Let each browser draw a local view of the accepted state. Treat an original room, two players and a reconnect as the first useful deliverable.

The two upstream projects answer different questions. REMAO shows that a desktop executable can be left out of the browser runtime. Preservation shows how easily lifecycle errors can corrupt what a player sees. ALO-RE can test both findings without combining source trees.

## Options considered

| Approach | What it buys | Unresolved cost | Decision |
| --- | --- | --- | --- |
| Join both repositories in one process | Existing features would be close to each other in the tree | Two session models, incompatible saves, overlapping simulations, conflicting rules and unclear code reuse rights | Reject for the prototype |
| Put a browser gateway in front of Preservation | Potential to retain one existing world | Stateful translation, client-specific content, transition ordering, reconnect semantics and a second compatibility surface | Revisit only if a maintained browser interface and permissions become available |
| Extend REMAO as the sole server | Already demonstrates browser play | Sequel-specific game assumptions, content dependencies and permission questions. No established compatibility with first-title data | Retain as a design reference |
| Build a small original vertical slice | Few dependencies, measurable behavior and a clear ownership boundary | More work for future gameplay. No existing character or content compatibility | **Recommended** |

These are relative engineering judgments. No benchmark or license grant is implied.

## Proposed system

```mermaid
flowchart LR
    A[Browser A] -->|commands| G[WebSocket session]
    B[Browser B] -->|commands| G
    G -->|validated intent| W[Single world owner]
    W -->|commit| D[(SQLite)]
    W -->|snapshots and results| G
    G -->|authorized view| A
    G -->|authorized view| B
    C[Original room definition] --> W
    H[Same-origin HTTP] -->|UI and visual manifest| A
    H -->|UI and visual manifest| B
```

| Boundary | Owns | Must leave to another component |
| --- | --- | --- |
| Browser | Input, prediction-free drawing, camera, focus, pending state, reconnect affordance | Collision decisions, ownership, final location |
| HTTP layer | Same-origin app shell, local static files, anonymous test identity | World simulation |
| Session | Origin validation, message shape, connection lifetime, sequence numbers, bounded output | Terrain rules and save mutations |
| World | Room membership, movement, scene readiness, monotonic room revision | Socket writes and UI |
| Storage | Stable player identity, current room and tile, schema version | Ephemeral connection state, animation and chat |
| Content | Original map dimensions, collision grid and visual revision | Current players and account data |

### Technology choices

- **Browser** — TypeScript and Canvas 2D are sufficient for a grid and two original markers. DOM elements provide readable connection status and keyboard controls. A framework such as Preact can wait until multiple interactive panels justify it.
- **Server** — Python with an established asynchronous HTTP/WebSocket library such as aiohttp. Keep the world model independent of that library. Use one process initially. A second independent worker would create a second world unless both coordinate ownership.
- **Persistence** — SQLite with a single writer and explicit transactions. Use generated fixtures for tests and an ignored local database for manual runs. Measure commit latency before choosing a different database.
- **Delivery** — Localhost and one origin for the prototype. A desktop shell, account service, external login, public deployment and high-availability design are separate decisions.

## Worked behavior

### Join and move

1. The server resolves a local test identity. The browser chooses a direction, never an owner or final tile.
2. A joining session receives the room identity, content revision, unique scene generation and its player ID. The UI loads the original room and signals readiness.
3. The server sends an authoritative snapshot. Commands received before readiness have no game effect.
4. The world processes one movement command at a time. It checks the active session, expected scene, valid direction, map bounds, terrain and destination occupancy.
5. On success the server commits the new position. It then advances the room revision and publishes a fresh snapshot. On storage failure the previous authoritative state remains in force.
6. The renderer may animate between accepted positions. It never writes its interpolated position back to the server.

### Reconnect in the middle of a move

Assume the database commits the move and the browser loses the connection before the result arrives. The next connection receives the saved tile in a fresh snapshot. The browser discards pending inputs from the old connection. It does not replay the move. If the commit failed, the old tile remains. These rules avoid duplicate movement without promising exactly-once network delivery.

### Content mismatch

The scene includes an immutable map revision. If the client cannot load that revision, show an explicit error, keep input disabled and offer a reload. Never assume that an unknown map is empty terrain. Test with a missing revision and a deliberately delayed load.

## Data ownership and failure boundaries

| Record | Lifetime | Invariant |
| --- | --- | --- |
| Player | Durable | Server-generated opaque ID. No identity is taken from a client movement message. |
| Position | Durable | One room instance and valid tile per player. Save changes atomically. |
| Room view | Process lifetime | Each membership or location change advances its revision. A later revision replaces an earlier view. |
| Scene generation | Connection or room entry | Unique per viewer per entry. Retire it on disconnect or travel. |
| Command receipt | Active connection | One result per processed sequence. A duplicate cannot mutate the world twice. |

For the first room, reserve a returning player's tile while they are offline. A fresh guest receives the first free spawn tile. Return a visible room-full result when there is no space. This intentionally favors deterministic two-player tests. Reset fixtures between tests. Do not extend indefinite reservations to a public service without an expiry and relocation policy.

## Safety and operations

- Bind to loopback by default. Allow only the local UI origin. Keep identity in an opaque server-issued cookie, scoped to the app, unavailable to JavaScript and excluded from logs. Use a secure cookie when running under HTTPS.
- Use a bounded message size, per-connection rate limit and bounded output queue. When a consumer falls behind, replace queued snapshots with the newest complete view. Never let one slow browser block the world.
- Record disconnect reason, room revision, command result, queue depth and storage latency. Keep personal information and session tokens out of test reports.
- Use original local fixtures. No upstream databases, client downloads, hosted endpoints, third-party account data or administrator panels are part of this design.
- Keep public release separate from prototype acceptance. Before any public pilot, review identity, abuse handling, content rights, backup restoration, TLS, dependency updates and resource limits.

## When to revisit

Full snapshots simplify recovery for two players. Consider changes-only updates after measuring message sizes and bandwidth. Require revision-gap recovery before switching. Consider a GPU renderer only after a reproducible frame-time problem. Consider a different storage engine only after measuring writer contention. In each case, retain the two-browser recovery test as the baseline.
