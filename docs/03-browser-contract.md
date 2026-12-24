# ALO-RE browser contract v1

[Architecture decision](02-architecture.md) · [Acceptance tests](04-validation.md)

This is a proposed protocol for a new local test environment. All names, dimensions, messages and thresholds below are design choices. They carry no compatibility claim with any existing game or service.

## Original test room

Use a 7 × 5 grid called **Lantern Yard**. The origin is the top left. East increases x, south increases y. Each step covers one tile. The boundary and the central pillar are blocked. A and B mark the first two spawn positions on otherwise walkable floor.

```text
    0123456
0   #######
1   #A...B#
2   #..#..#
3   #.....#
4   #######
```

Assign additional free tiles in row-major order after the two preferred spawns. The art can be rectangles, two labeled circles and an original lantern shape. Use a single local map definition for the collision grid and visual manifest. Changing terrain requires a new content revision.

## Identity, ordering and lifecycle

Four values serve different purposes. A **player** persists across sessions. A **room** names one instance. A **scene** identifies a viewer's current admission to that room. A **revision** orders accepted room states. Never use an item's array position, a display name or a connection as a durable player ID.

```text
connect → loading → ready → active → disconnect
            ↑                  │
            └── new scene ─────┘
```

- The server assigns the player from an opaque local session. The newest connection for the same player supersedes the old one. Ignore callbacks from a superseded connection, including its close callback.
- Loading starts with `welcome`. A matching `ready` admits the player and triggers a full `snapshot`. A repeated ready for the same active scene resends the current view without a second admission.
- Begin input at sequence 1 on each new scene. Send one command at a time in v1. Server processing is serialized per room. Process the expected sequence once and cache its result. Return the cached result for a retry of that sequence. A retry with a different body is an error.
- Consume a valid expected sequence on either acceptance or gameplay rejection. Ignore older results and reject gaps without advancing the expected sequence. Invalid envelopes, loading-state commands and stale scenes do not consume sequence numbers.
- Revisions increase once on each visible join, leave or successful move. Each viewer receives their own scene ID. Full snapshots can skip revisions. Drop prior-scene snapshots and older revisions. An equal revision is an idempotent refresh.
- On disconnect, disable movement, clear pending input and wait for a new welcome. Remove the disconnected player from live views, retain their saved position and use a new scene on return. Compare revisions only within the current scene.

## Message shapes

Use JSON text frames and version `1`. The following names define the proposed interface. Treat identifiers as opaque strings, positions as pairs of integers and counters as nonnegative safe integers. Reject unknown kinds and malformed fields before applying an action.

| Direction | Kind | Required payload beyond `v` and `kind` |
| --- | --- | --- |
| Server → browser | `welcome` | `player`, `room`, `scene`, `map`, `contentRev` |
| Browser → server | `ready` | `scene`, `contentRev` |
| Server → browser | `snapshot` | `scene`, `room`, `rev`, `players` containing complete visible positions |
| Browser → server | `step` | `scene`, `seq`, `dir` in `N E S W` |
| Server → requester | `result` | `scene`, `seq`, `ok`, `rev` and `reason` on failure |
| Server → requester | `error` | `code`, optional `scene` and `expectedSeq` when meaningful |

An accepted result confirms persistence. Only a snapshot changes rendered positions. Send the result before the requester's updated snapshot. Let the browser issue its next step once the matching result and a snapshot at least as recent as its revision are available. A rejection can use the already displayed revision.

Reject occupied or blocked steps with `occupied` or `blocked`. Reject a failed write with `storage_unavailable` and preserve both the tile and revision. Errors before command processing include `not_ready`, `stale_scene`, `revision_mismatch` for content, `bad_message`, `sequence_gap`, `sequence_conflict`, `old_sequence` and `room_full`. If a current view is missing after a timeout, reconnect for a full snapshot.

## Worked trace

Read the following JSON array as a test transcript. The `from` and `to` fields describe observation points and are outside the message. The first seven entries admit A and B and update both views. A then steps east, hits the wall to the north and retries the rejected command. The room revision stays at 3 during the rejection and retry.

```json
[
  {"from":"server","to":"A","message":{"v":1,"kind":"welcome","player":"a","room":"yard-1","scene":"a1","map":"yard","contentRev":"yard-v1"}},
  {"from":"A","to":"server","message":{"v":1,"kind":"ready","scene":"a1","contentRev":"yard-v1"}},
  {"from":"server","to":"A","message":{"v":1,"kind":"snapshot","scene":"a1","room":"yard-1","rev":1,"players":{"a":[1,1]}}},
  {"from":"server","to":"B","message":{"v":1,"kind":"welcome","player":"b","room":"yard-1","scene":"b1","map":"yard","contentRev":"yard-v1"}},
  {"from":"B","to":"server","message":{"v":1,"kind":"ready","scene":"b1","contentRev":"yard-v1"}},
  {"from":"server","to":"B","message":{"v":1,"kind":"snapshot","scene":"b1","room":"yard-1","rev":2,"players":{"a":[1,1],"b":[5,1]}}},
  {"from":"server","to":"A","message":{"v":1,"kind":"snapshot","scene":"a1","room":"yard-1","rev":2,"players":{"a":[1,1],"b":[5,1]}}},
  {"from":"A","to":"server","message":{"v":1,"kind":"step","scene":"a1","seq":1,"dir":"E"}},
  {"from":"server","to":"A","message":{"v":1,"kind":"result","scene":"a1","seq":1,"ok":true,"rev":3}},
  {"from":"server","to":"A","message":{"v":1,"kind":"snapshot","scene":"a1","room":"yard-1","rev":3,"players":{"a":[2,1],"b":[5,1]}}},
  {"from":"server","to":"B","message":{"v":1,"kind":"snapshot","scene":"b1","room":"yard-1","rev":3,"players":{"a":[2,1],"b":[5,1]}}},
  {"from":"A","to":"server","message":{"v":1,"kind":"step","scene":"a1","seq":2,"dir":"N"}},
  {"from":"server","to":"A","message":{"v":1,"kind":"result","scene":"a1","seq":2,"ok":false,"rev":3,"reason":"blocked"}},
  {"from":"A","to":"server","message":{"v":1,"kind":"step","scene":"a1","seq":2,"dir":"N"}},
  {"from":"server","to":"A","message":{"v":1,"kind":"result","scene":"a1","seq":2,"ok":false,"rev":3,"reason":"blocked"}}
]
```

**Recovery exercise** — Drop A's connection immediately after the successful commit and before the result reaches A. B eventually sees only B. A reconnects with the same local identity and a fresh scene, at (2, 1). Both views converge. A late message tagged `a1` has no effect. A fresh command starts at sequence 1.

## Deliberate limits

This contract covers admission, movement, visibility and recovery. It omits real accounts, combat, trading, client imports and cross-server travel. Add a new version for incompatible changes. Keep this transcript as a permanent regression fixture once implementation begins.
