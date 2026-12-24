# ALO-RE

**Can the REMAO browser client and SoulOfKarma server be combined?** A browser-based multiplayer RPG is feasible. A direct merge would leave the browser and server disagreeing about what a character is, which map is ready, how movement works and who owns an item. A WebSocket bridge alone cannot resolve these differences.

**Recommended approach**

Study REMAO's browser architecture and Preservation's game-state tests. Start with one independent server, one browser client and one original test map. Check whether two players can move, disconnect and return to the same authoritative world before committing to a larger project.

## RE:AO feature research

The [public site guide](docs/05-reao-guide.md) connects the project’s player-facing pages with its release history. The strongest link to Myth Angels Online is the Dimensional Rift. The 152 maps without expansion labels match the published Rift stage count, with live availability still unverified.

| Start here | What you will find |
| --- | --- |
| [Feature catalog](docs/06-feature-catalog.md) · [CSV](docs/reao-features.csv) | 73 groups organized by player activity, with a source for each observation |
| [Dimensional Rift and Angel Baby](docs/07-rift-and-helper.md) | MAO attribution, party play, rewards, eight helper tabs and lessons for independent tests |
| [Map summary](docs/reao-map-summary.csv) | Aggregate counts for 29 named expansion labels and the blank group |

## Reading guide

| Question | Document |
| --- | --- |
| What do the two repositories actually implement? | [Source review and compatibility findings](docs/01-source-review.md) |
| What would each integration approach cost us? | [Architecture decision and design](docs/02-architecture.md) |
| What exactly should the browser and server exchange? | [Proposed contract and worked example](docs/03-browser-contract.md) |
| What should be built and tested first? | [Milestones and acceptance tests](docs/04-validation.md) |
| How should the next contributor start? | [Copyable next-session prompt](NEXT_SESSION.md) |

## Status

This repository contains research and a proposed design. There is no runnable client, server or demonstrated interoperability here yet. The review used pinned source revisions and public documentation. We did not execute either upstream game or test authenticated RE:AO gameplay.

[RE:AO](https://re-ao.fyi/) demonstrates a browser delivery model. Its complete server implementation and exact upstream ancestry remain unverified. The related repositories contain community projects. This review found no evidence that either supplies USERJOY's original production server.

## Scope of the prototype

The proposed first build is a small original multiplayer environment for testing browser and server behavior. Use original content or material supplied for the project with appropriate rights. No third-party game files, production databases, original client installation, accounts or connection to a public game service are needed.

The proposed architecture and test thresholds are engineering recommendations, open to revision after the first measured run.
