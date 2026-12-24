# RE:AO public site and feature guide

[Project overview](../README.md) · [73 feature groups](06-feature-catalog.md) · [Rift and helper analysis](07-rift-and-helper.md) · [Feature CSV](reao-features.csv) · [Map CSV](reao-map-summary.csv)

**Snapshot reviewed 24 December 2026.** The most recent history entry returned by the [news feed](https://re-ao.fyi/api/sitio/news.json) was `r41is263`, dated 28 November 2026 at 21:30. That is a timestamp on the published data. The live game's deployment and configuration were not independently verified.

## What stands out

RE:AO connects several activities that could easily feel separate. A player can discover an item in the wiki, see a Rift as a source, look for a group, see their contribution after a run and spend rewards on progression. During the Grand Opening, adventurers, producers and dungeon players all contributed to a common goal. That combination gives players reasons to move between systems.

The clearest documented connection to Myth Angels Online (MAO) is the **Dimensional Rift**. RE:AO calls these MAO dungeons on its [homepage](https://re-ao.fyi/). Its [Rift interface](https://re-ao.fyi/js/ui/mao_dungeons_r41di.js) credits a REMAO adapter. Three independent observations within the public materials point to 152 stage maps. A player still needs to distinguish an indexed stage from an open, completable run.

**What this changes for ALO-RE.** A second content source can share an interface with the surrounding game. That observation supports testing a second original room after the current two-player milestone. The evidence does not establish that RE:AO runs the public REMAO server or the SoulOfKarma server. The [earlier architecture decision](02-architecture.md) still applies.

## Public site map

| Player goal | Where to look | What the surface establishes |
| --- | --- | --- |
| Learn about the project | [Home](https://re-ao.fyi/) | Server clock and status, overview, play choices, community and Discord links |
| Start a session | [Play](https://re-ao.fyi/play) · [Register](https://re-ao.fyi/register) · [Sign in](https://re-ao.fyi/sign-in) | Browser entry, email and account controls, character selection |
| Manage a character | [Account](https://re-ao.fyi/account) · [Account interface text](https://re-ao.fyi/site/strings.js) | The public labels describe character summaries, shared balance and recovery from a stuck position. The dashboard requires sign-in. |
| Use a desktop client | [Download](https://re-ao.fyi/download) | Launcher choices, update and repair, display preferences and multi-window play |
| Follow releases | [News](https://re-ao.fyi/news) · [Published feed](https://re-ao.fyi/api/sitio/news.json) | Player announcements and cumulative development history |
| Understand an event | [Event page](https://re-ao.fyi/event) · [Grand Opening](https://re-ao.fyi/news#n-2026-11-14-81d689) | Event phases, instructions and collective progress. The page can exist when an event is inactive. |
| Explore game data | [Wiki](https://re-ao.fyi/wiki) · [Wiki index](https://re-ao.fyi/api/wiki/indice.json) | Twelve linked sections, entry previews and search. The in-game wiki shares the viewer. |
| Review the rules | [Terms](https://re-ao.fyi/terms) · [Privacy](https://re-ao.fyi/privacy) | Volunteer fan project, conduct expectations, restrictions on copying game files and using external automation |

## Feature index

The [full catalog](06-feature-catalog.md) assigns one primary evidence type to each row. **10 page findings, 43 interface findings and 20 release-note findings** cover 73 editorial groups. These numbers describe this review. They are not a count of individually enabled features.

| Area | Rows | Highlights |
| --- | --- | --- |
| [Site and account](06-feature-catalog.md#site-and-account) | F01–F09 | Play choices, accounts, character management and test world |
| [Discovery and controls](06-feature-catalog.md#discovery-and-controls) | F10–F16 | Wiki, keyboard navigation, previews, HUD and chat |
| [World and progression](06-feature-catalog.md#world-and-progression) | F17–F25 | Travel, combat, dual jobs, quest tracking and achievements |
| [Dungeons and bosses](06-feature-catalog.md#dungeons-and-bosses) | F26–F35 | Rift, native dungeons, field bosses and tower |
| [Items and economy](06-feature-catalog.md#items-and-economy) | F36–F45 | Storage, collections, enhancement, trade and currencies |
| [Production and companions](06-feature-catalog.md#production-and-companions) | F46–F54 | Gathering, orders, pet evolution, rides and Angel Baby |
| [Social and housing](06-feature-catalog.md#social-and-housing) | F55–F62 | Groups, relationships, leagues, farms and visitors |
| [Competition and events](06-feature-catalog.md#competition-and-events) | F63–F73 | Territorial play, battles, quiz, minigames and community goals |

## What the wiki counts

The [public index](https://re-ao.fyi/api/wiki/indice.json) returned the following totals. An entry can also participate in other sections. For example, a box may be an item. Summing across sections would double-count concepts.

| Wiki section | Records | Question a player can investigate |
| --- | ---: | --- |
| [Items](https://re-ao.fyi/wiki#items) | 29,228 | What is this for and how can I obtain it? |
| [Skills](https://re-ao.fyi/wiki#skills) | 3,350 | What changes between ranks? |
| [Monsters](https://re-ao.fyi/wiki#monsters) | 2,637 | Where does it appear and what might it drop? |
| [NPCs](https://re-ao.fyi/wiki#npcs) | 2,192 | Who sells an item or offers a quest? |
| [Boxes](https://re-ao.fyi/wiki#boxes) | 2,066 | Which rewards and odds are listed? |
| [Quests](https://re-ao.fyi/wiki#quests) | 1,363 | Where does a quest begin and what does it reward? |
| [Rides](https://re-ao.fyi/wiki#rides) | 1,296 | How do rides and robots compare? |
| [Pets](https://re-ao.fyi/wiki#pets) | 1,050 | What forms and abilities are available? |
| [Maps](https://re-ao.fyi/wiki#maps) | 528 | Which encounters, exits and services are nearby? |
| [Sets](https://re-ao.fyi/wiki#sets) | 246 | What bonuses go together? |
| [Boss Eggs](https://re-ao.fyi/wiki#eggs) | 227 | What field bosses are associated with a map? |
| [Shops](https://re-ao.fyi/wiki#shops) | 110 | Where and at what price is something sold? |

## Reading the map records

The [map list](https://re-ao.fyi/api/wiki/maps.json) returned 528 unique record IDs and 496 distinct display names. Each row supplies a name, minimum and maximum level, PvP flag, expansion label, monster count and NPC count. The [expansion summary](reao-map-summary.csv) reports aggregate counts only.

| Group | Records | Distinct names in group | PvP flagged | Positive monster count | Positive NPC count | Both levels zero |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 29 named expansion labels | 376 | 345 | 64 | 236 | 347 | 173 |
| Blank expansion | 152 | 152 | 0 | 152 | 152 | 0 |
| Entire list | 528 | 496 | 64 | 388 | 499 | 173 |

**Names are ambiguous.** [Dragon's Lair in Sun Sea Maze](https://re-ao.fyi/wiki#maps?id=403) and [the other Dragon's Lair](https://re-ao.fyi/wiki#maps?id=20059) share a display name. That is the single name common to the two groups. It explains why 345 plus 152 yields 497 group names and only 496 global names.

**The PvP flag has limits.** The 64 flags occur in World (28), Atlantis (10), Forest (8), Dungeon (6), Desert (6) and Floating (6). Battlefield rules and scheduled events can have additional conditions. A zero level range also needs context. Treat it as a published zero value, without inferring that a map is empty, trivial or unavailable.

## How to read the evidence

- The feed contained two public announcements and 12 history entries. Each newer notes field ended with the complete text of the preceding one. The review used the newest field once and consulted the two announcements separately. Summing mentions across all entries would exaggerate activity.
- The [beta post](https://re-ao.fyi/news#n-2026-10-11-0) is dated October 11. The [version 1.0 post](https://re-ao.fyi/news#n-2026-11-14-81d689) is dated November 14. Internal build tags, public releases and temporary events refer to different things.
- Counts use the published column names in the maps document. Group by the exact expansion string, count unique IDs and names separately and compare the row count with the Maps entry in the wiki index. No ranges were filled in and no blank label was renamed.
- The catalog draws on public pages, the linked viewer and game interface, and published development notes. No registration, gameplay session, staff access or live transaction was used. Conditional controls, test environments, unpublished changes and gated features limit completeness.
- The links point to changing public material. For a future update, record the latest history tag, repeat the map and category checks and review changed conclusions before updating the counts.

This review publishes summaries and aggregate counts. It includes no upstream game code, raw game-data tables, artwork, player records or client downloads.
