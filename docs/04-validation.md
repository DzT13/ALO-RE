# Validation plan and milestone gates

[Architecture](02-architecture.md) · [Contract](03-browser-contract.md) · [Next session](../NEXT_SESSION.md)

All results below are **expected**. No runtime test has been executed against ALO-RE or either upstream project as part of this documentation review.

## M1 · Two browsers in Lantern Yard

Build one local, original room. The proof is two independent browser sessions showing the same committed state through a collision and a reconnect. A static scene alone cannot satisfy the milestone.

### Suggested implementation order

| Step | Work | Evidence required |
| --- | --- | --- |
| 1 | Define the 7 × 5 room, bounds, blocked cells and spawn order as original fixtures. | Deterministic tests for both spawn cells, the wall, pillar and occupancy. |
| 2 | Implement a pure movement decision and a serialized world owner. | Replay the [worked trace](03-browser-contract.md) with deterministic IDs or compare after normalizing IDs. |
| 3 | Add temporary SQLite storage and fault injection at the commit boundary. | Failed transactions leave the prior view intact. Fresh process loads the last accepted position. |
| 4 | Connect one HTTP/WebSocket service with anonymous local identities. | Two clients in separate cookie contexts receive consistent snapshots. |
| 5 | Draw the grid and labeled markers. Add keyboard and on-screen direction controls plus a visible connection state. | A person can distinguish themselves, move once per input and see a blocked move. |
| 6 | Automate browser recovery with two isolated contexts. | Save the test command, summarized output and an original screenshot or trace of both views. |

Use a temporary directory and a fresh database for each test. Avoid fixed sleeps. Wait for socket admission and specific snapshot revisions with a bounded timeout. Retain the last non-sensitive event on timeout. Require one command to start the app and one to run the suite from a clean checkout.

### Acceptance matrix

| ID | Exercise | Pass condition |
| --- | --- | --- |
| T01 | Open A and B using separate cookie jars. | A starts at (1,1), B at (5,1). Both show exactly two distinct players after admission. |
| T02 | Hold B's ready message. Submit a step while loading. | No new visible B until ready. Reject the early step without consuming sequence 1. |
| T03 | A steps east, then north. | East commits once at (2,1). North is blocked. B sees no movement into the wall. |
| T04 | From (3,1), request south into (3,2). | The pillar blocks movement. A missing map revision also prevents entry. |
| T05 | Retry an accepted step and a rejected step. Then reuse the most recent sequence with a different body. | Identical retries return their cached result. Conflicting reuse is rejected. Neither changes the world twice. |
| T06 | Skip a sequence and then send the expected one. | Gap produces an error with the expected sequence. The valid follow-up still works. |
| T07 | Put A at (2,1) and B at (4,1). Both target (3,1) concurrently. | Exactly one succeeds, one receives `occupied`. Both clients converge to the same winner. |
| T08 | Disconnect A after a commit and before the result. Reconnect using A's identity. | A recovers the committed tile once and gets a new scene. B sees one A. |
| T09 | Reopen A in the same identity context. Deliver a late close callback and snapshot from the old connection. | Old state cannot erase, duplicate or move the new A. |
| T10 | Start two instances of the same layout in a world-level test. Move one player. | Each snapshot contains only members of the correct instance. No room picker is required. |
| T11 | Make the next position write fail, then resume storage. | No success or new position is published on failure. Retry as a fresh command after recovery. |
| T12 | Restart the process with the same test database and identities. | Players recover their last committed tiles. Room revisions may restart under fresh scene IDs. |
| T13 | Submit missing fields, a non-cardinal direction, an extra player ID and an unsupported version. | No mutation. A valid connection can still play. Reject unexpected input fields. |
| T14 | Pause one test reader while the other moves. | Queues stay bounded. The active browser continues. The slow client gets a fresh view or a clean reconnect. |
| T15 | Inspect the page at 360 × 740 and 1280 × 720. | Controls, status and room fit without overlap. Keyboard and pointer both work. The room remains recognizable without color. |

### Measurements and release decision

Start with correctness. For a local baseline, script 100 legal alternating steps with both clients ready, one command in flight per sender. Measure from input to the first rendered snapshot containing the accepted position in each browser. Use one automation clock or report each duration separately. Capture median, p95, maximum queue depth and reconnect time. Log the machine, browser, commit and sample size. A reasonable initial local target is p95 under 250 ms and recovery under 3 seconds after the server becomes reachable. These are proposed targets for the experiment.

**M1 passes** when T01–T15 pass, results are recorded, both sessions converge after restart, and no upstream content or external game connection is required. Investigate missed latency targets separately and record either a fix or a measured explanation. Failed consistency checks block the next milestone.

## M2 · Reliable interactions

Only after M1, add one original NPC and a single repeat-safe delivery task. Give a test player two identical item types with distinct instance IDs. Consume exactly one instance, reject stale revisions and prevent duplicate rewards after reconnect. Exercise a full bag and a forced transaction failure. Verify quantities and rewards after a restart. Add a second room and test transition isolation with delayed visual loading.

## M3 · Content and operational readiness

Version the content manifest. Include author, source, rights, attribution, revision and a validation result for each addition. Reject broken references in CI. Add a backup-and-restore drill, persistent session policy, privacy review, load profile and dependency review before considering public access. Decide separately whether account registration, chat, moderation or distribution are needed.

## Evidence template

```text
Revision and test date
Environment and browser versions
Clean start command
Test command
Passed / failed / skipped cases with reasons
Two-browser evidence
Restart and rollback evidence
Step latency median and p95, maximum queue depth, reconnect time
External dependencies and fixture provenance
Open defects, decision and next smallest experiment
```
