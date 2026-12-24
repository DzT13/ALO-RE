# What the two projects can teach ALO-RE

[Overview](../README.md) · [Architecture decision](02-architecture.md)

## Evidence and limits

This is a static review. The links below pin the sources so later changes can be distinguished from the evidence behind this assessment. The word *observed* means a behavior is visible in code, documentation or the public website. No end-to-end compatibility or performance result is implied.

| Reference | Revision | Role |
| --- | --- | --- |
| [frankolivari/REMAO](https://github.com/frankolivari/REMAO/tree/9a35d7067ba47a8d518618366982067d78eb47c1) | `9a35d7067ba47a8d518618366982067d78eb47c1` | A web client and game server for a project related to Myth Angels Online, the sequel. Includes its own demo world. |
| [SoulOfKarma/Angels-Online-Preservation](https://github.com/SoulOfKarma/Angels-Online-Preservation/tree/a558418d548fe48b8afb9526751f2e3be4c84cc5) | `a558418d548fe48b8afb9526751f2e3be4c84cc5` | Community server for the first title, aimed at a separately installed desktop client. |
| [RE:AO](https://re-ao.fyi/) | Live site, subject to change | Evidence for browser delivery and a separate desktop launcher. |

## What is actually shared?

1. REMAO explicitly identifies a shared resource reader and asset decoder in [Architecture](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/docs/ARCHITECTURE.md#L20-L27), [Development](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/docs/DEVELOPMENT.md#L5-L15) and [Assets](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/docs/ASSETS.md#L32-L39). This establishes a real technical relationship with RE:AO. It says nothing about interchangeable account stores, rules or message formats.
2. Preservation credits information sent by the RE:Angels Online team in its [album research](https://github.com/SoulOfKarma/Angels-Online-Preservation/commit/80cc08d06a1797e3e31cac0f4ddf5f2c3caf1b79) and [systems research](https://github.com/SoulOfKarma/Angels-Online-Preservation/commit/2955daf3db559c7bdc8861fc66afdf920b10d19e). The [gameplay follow-up](https://github.com/SoulOfKarma/Angels-Online-Preservation/commit/336faddff3bffa7781c9b12bde62ab6ea91463a1) explicitly distinguishes observed data from assumptions. Sharing research does not establish a common runtime.
3. RE:AO's [play page](https://re-ao.fyi/play) loads JavaScript and a canvas. Its [download page](https://re-ao.fyi/download) describes desktop access to the same game. The [release announcement](https://re-ao.fyi/news#n-2026-11-14-81d689) confirms both modes. These public surfaces establish feasibility. They do not identify a complete public backend repository or guarantee that either upstream can connect to the service.

**Consequence for ALO-RE** — Treat the two public repositories as independent references. A common file reader solves a content access problem. An interactive client also needs an agreed state model, command semantics, ownership, timing and recovery behavior.

## Trace A · REMAO

**The browser has its own game loop and UI.** The [HTML entry](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/web/index.html#L9-L17) imports Preact and HTM and creates a canvas. The [scene renderer](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/web/js/scene.js#L103-L117) selects a 2D drawing context. The [network module](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/web/js/network.js#L15-L40) exchanges JSON over WebSocket. The server [batches outbound messages](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/server/main.py#L294-L327). One WebSocket frame can contain several events, so a generic one-frame-to-one-action translator would already have the wrong abstraction.

**The server owns the simulation.** [Startup](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/server/main.py#L375-L392) joins content, saves, world and HTTP service. [Session dispatch](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/server/session.py#L64-L104) associates commands with a player and world. In the [movement handler](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/server/session.py#L442-L461), a requested path goes through player-state checks and [map validation](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/server/world.py#L2276-L2292). A [scheduled loop](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/server/world.py#L2617-L2635) advances maps with players. The browser depends on those semantics even if every image is replaced.

**The demo world is the strongest feasibility evidence.** [Starfall Vale](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/docs/OWN_WORLD.md#L5-L22) separates its own content from an optional proprietary game pack. Its [test harness](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/tests/prueba_mundo_propio.py#L102-L125) starts a server against temporary data and connects a test client. That pattern makes it possible to evaluate browser gameplay with a small, independent fixture. It does not imply that Starfall Vale is licensed for redistribution.

## Trace B · Angels Online Preservation

**The client contract is different.** The [README](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/README.md#L565-L579) identifies 8.7.6.1 as the tested client. The [session module](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/session.py#L19-L40) depends on binary framing and a message codec. Its [input handling](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/session.py#L197-L235) consumes bytes. Login and world state have distinct responsibilities. A browser needs a semantic model for the resulting events, including which ones are still relevant when a new scene opens.

**Transitions are a key source of failure.** The [map-load barrier](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/session.py#L125-L158) separates old-scene effects from updates such as chat and inventory that must survive the transition. The [regression tests](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/tools/test_map_loading.py#L31-L86) cover ordering, stale actions and deferred events. The [presence model](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/presencia.py#L329-L342) distinguishes instances of the same map. Rendering every player who shares a map number would put unrelated groups in the same space.

**Some reasoning transfers cleanly.** The [delivery calculation](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/producer_orders.py#L30-L66) checks expected inventory before changing a copy. That suggests a useful test for stale purchases. The [group quest tests](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/test_equipo_misiones.py#L120-L220) distinguish shared credit from players in another map. These are examples of testable business rules, independent of graphics or network encoding.

**Record uncertainty.** The [Star Blessing notes](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/estrellas.py#L1-L12) explicitly say that probability values are missing from client material. The [Rust port notes](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/docs/PORT_RUST.md#L1-L6) describe Python as the behavioral reference during migration. Neither the existence of data files nor the existence of a second implementation proves exact original behavior.

## Compatibility matrix

| Boundary | REMAO observation | Preservation observation | Decision for the prototype |
| --- | --- | --- | --- |
| Transport | Browser commands, JSON batches | Desktop binary session with ordered lifecycle | Define one browser contract. Avoid a pass-through proxy. |
| Session | Web session refers to a live world and selected player | Login, world and loading phases affect message handling | Admit commands only after the scene is ready. |
| Movement | Path checked against player and map state | [Walkability helper](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/transitable.py#L33-L45) treats a missing map as passable | Reject unknown maps and illegal steps explicitly. This comparison concerns that helper only. |
| Visibility | [World tracks live maps](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/server/world.py#L2568-L2584) | Instance and party context influence visibility | Use an opaque room instance ID. Two copies of one map remain isolated. |
| Identity | [Autoincrement character ID](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/server/saves.py#L21-L25) and [JSON save by ID](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/server/saves.py#L124-L134) | [Account and slot form the primary key](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/cuentas.py#L102-L120). Character ID is a separate column. | Use new IDs. Never equate character ID, account, slot or connection. |
| Inventory | [Bag lists with container and count](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/game/server/items.py#L414-L434) | [Runtime item instances](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/inventario.py#L155-L172) and [slot quantities](https://github.com/SoulOfKarma/Angels-Online-Preservation/blob/a558418d548fe48b8afb9526751f2e3be4c84cc5/server/producer_orders.py#L36-L47) | Keep item type, item instance, count and slot distinct. Defer inventory until reconnect works. |
| Content | Browser-specific presentation and own-world mode | Desktop client and version-dependent content | Use an original map with explicit dimensions, collision and revision. |
| Testing | Temporary-world integration | Transition, inventory and group regressions | Combine the testing ideas using independent fixtures. |

### Two failure examples

**Save collision.** Suppose two different accounts both use character slot 0. Importing by slot alone would overwrite one record. Treat any future data migration as a separate project with an explicit source namespace, stable identity mapping, dry run and rollback. Do not import upstream databases into the prototype.

**Stale movement.** A character leaves room A. A delayed movement update from A arrives after room B has loaded. Both might use the same map and coordinates. The renderer needs a new scene generation to discard the old update. A room name or a WebSocket connection alone cannot settle that question.

## Reuse and provenance

At review time neither root tree showed a standard license file and GitHub reported no detected repository license. This is a preliminary licensing check. Public visibility alone does not grant general rights to copy or distribute code. Check [GitHub's licensing guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository), specific file notices and author permissions before reusing anything.

REMAO's [contribution guidance](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/CONTRIBUTING.md#L5-L10) excludes client content. [RE:AO's terms](https://re-ao.fyi/terms) prohibit copying or redistributing game files and assets from its service. ALO-RE can document the engineering principles independently. Keep a record of origin, rights, scope of use and attribution for any future supplied material.

## What could change the decision?

- A maintained, documented browser API for Preservation with a working independent demo would justify re-evaluating a single-backend adapter.
- Compatible reuse permissions and passing contract tests could justify evaluating a component individually. Preserve the review revision when testing that claim.
- A requirement to support an existing desktop client or saved accounts would require a separate compatibility study. No such compatibility is assumed here.
