# Next session · Ready-to-paste prompt

Copy the block into a new coding session with access to [DzT13/ALO-RE](https://github.com/DzT13/ALO-RE).

```text
Work in DzT13/ALO-RE. Read the current README, any applicable AGENTS.md and docs/01 through docs/04 in numerical order. Use docs/05-reao-guide.md, docs/06-feature-catalog.md and docs/07-rift-and-helper.md as optional research. The 73 feature groups are observations about another project. Keep this session scoped to M1. Inspect the current branch, git status and recent changes first. Preserve existing work. The initial review was documentation only. Check for later implementation before choosing what to add.

Goal for this session
Implement milestone M1, the original Lantern Yard two-browser prototype described in docs/03-browser-contract.md and docs/04-validation.md. Work locally. Do not deploy a public service or message anyone.

Scope
Use original geometric visuals and the documented 7 × 5 test room. Keep this prototype self-contained. Do not copy or fetch game files, art, server databases, account data or implementation code from RE:AO, REMAO, Preservation or another game. No official client, third-party game connection, real credentials or music is needed. The two reference projects are prior architectural research. Treat any later supplied material as a separate scope and rights decision.

Engineering plan
1. If no stack exists, use a Python async HTTP/WebSocket server, SQLite, a TypeScript Canvas 2D client and a browser automation test runner. Use maintained libraries. Document versions and include lockfiles where supported. Serve the built UI and socket on one loopback origin.
2. Implement the deterministic map, the movement decision and the world owner first. Define one source of truth for collision. Add tests before the rendering layer. Reject invalid fields and enforce connection ownership.
3. Implement the v1 message shapes and lifecycle. Use ephemeral connection IDs, unique scene IDs, a stable local guest identity, room revisions and per-scene command sequences. Carry the local guest identity across a process restart. Use the worked trace as a fixture. The transcript envelope belongs to the test harness only.
4. Commit position changes atomically before showing success. Ensure a dropped reply, duplicate command, stale scene, delayed close callback and failed database write cannot create extra actions or ghost players.
5. Render both players and identify the local one without relying on color. Support keyboard and on-screen directional controls. Include clear loading, connected, blocked and reconnecting states. Keep input disabled until the first snapshot.
6. Run the acceptance matrix T01–T15. Use two independent browser contexts for two users and the same context for a replacement connection. Test both viewport sizes, record screenshots of original visuals, restart with the same database, and measure the proposed local baseline. Keep generated databases, secrets, logs and browser profiles out of git.
7. Add exact clean setup, start and test commands to README. Record results, measurements, known gaps and next steps in docs/05-m1-results.md. Update status and this handoff so the next session can resume accurately.

Completion
Keep changes on a focused branch. If the current session authorizes submission, open a reviewable pull request and link it. Report files changed, commands run, actual pass/fail/skip counts and unresolved risks. Do not claim tests passed without running them. Do not begin M2 or change the protocol silently. If something blocks M1, finish independent work and document the smallest reproducible blocker.
```

## Research update

The [feature guide](docs/05-reao-guide.md) and [Rift and helper findings](docs/07-rift-and-helper.md) add evidence for room isolation, reconnect and inventory receipts. Preserve M1 scope. In T10, let the rooms share the same display name and verify that only the correct players see one another. Future experiments are listed separately in the research.

## Research questions for a later session

- Does a maintainer publish an explicit license covering the specific code being considered? Record the source, revision and scope.
- Does any documented browser interface expose an independently testable, original-data example? Compare against the acceptance matrix before changing the architecture.
- Is existing desktop-client or historical save compatibility actually required? Each would change the scope substantially.

[Back to project overview](README.md)
