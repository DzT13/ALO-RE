# RE:AO feature catalog

[Site map and findings](05-reao-guide.md) · [Rift and Angel Baby](07-rift-and-helper.md) · [Filterable CSV](reao-features.csv)

These 73 rows group related player experiences. Each links to a primary source. They document what the project presents or reports, with no claim of live availability or exact behavior. Other relevant sources include the [game interface](https://re-ao.fyi/js/main.js), the [site copy](https://re-ao.fyi/site/strings.js) and the [wiki](https://re-ao.fyi/wiki).

- **Page** means that RE:AO advertises the feature or provides a player-facing page.
- **UI** means that a control, panel, label or navigation entry is present in the public interface. Some are conditional.
- **Notes** means that a release note mentions the feature. Search the linked news document for the build tag. A fix can describe an older behavior or a test-only change.

Use the CSV to filter by category, evidence or build. Treat the IDs as editorial references within this review. The catalog is separate from ALO-RE's development scope.

## Site and account

| ID | Feature | What a player encounters | Primary evidence |
| --- | --- | --- | --- |
| F01 | Home and status | Live status, server clock, maintenance messages and public version display. | [Page](https://re-ao.fyi/)  |
| F02 | Browser play | Play in a browser with character selection after sign-in. | [Page](https://re-ao.fyi/play)  |
| F03 | Desktop launcher | Windows, macOS and Linux download choices with updates and file verification. The page describes the same game on each platform. | [Page](https://re-ao.fyi/download)  |
| F04 | Multi-window play | The download guide documents a shared three-session limit per connection, including browser sessions. | [Page](https://re-ao.fyi/download)  |
| F05 | Account lifecycle | Registration, sign-in, verification, password recovery and acceptance of updated terms have dedicated flows. | [UI](https://re-ao.fyi/site/strings.js)  |
| F06 | Account dashboard | The dashboard describes shared Angel Gold, character location, level, last play and a stuck-character reset. | [UI](https://re-ao.fyi/site/strings.js)  |
| F07 | Separate test world | Eligible testers are shown a separate play option. Account text says characters, bank and balances stay separate. | [UI](https://re-ao.fyi/site/strings.js)  |
| F08 | Character management | Create, select, rename and delete characters. Availability can depend on account state. | [UI](https://re-ao.fyi/js/ui/start.js)  |
| F09 | Server community | News, Discord announcements, rules and privacy information link the site to the community. | [Page](https://re-ao.fyi/news)  |

## Discovery and controls

| ID | Feature | What a player encounters | Primary evidence |
| --- | --- | --- | --- |
| F10 | Shared wiki | The website and in-game reference use the same viewer. Players can open a specific entry by link. | [UI](https://re-ao.fyi/wiki)  |
| F11 | Global search | Cross-section search, keyboard navigation, sorting, favorites and recently viewed entries support repeat visits. | [UI](https://re-ao.fyi/js/ui/wiki_r41bq.js?v=3)  |
| F12 | Item discovery | Item sources include crafting, gathering, rewards, chests, drops, exchanges, shops and Rifts. Item previews show tier and related sets. | [UI](https://re-ao.fyi/js/ui/wiki_r41bq.js?v=3)  |
| F13 | Map discovery | Map pages connect monsters, NPCs, resources and exits. A minimap and markers provide spatial context. | [UI](https://re-ao.fyi/js/ui/wiki_r41bq.js?v=3)  |
| F14 | Visual preferences | Eight HUD color themes are advertised. The Rift tracker can be moved and reset. | [Page](https://re-ao.fyi/)  |
| F15 | Input and shortcuts | Rebindable controls, drag and drop, item tooltips, emote slots and quick actions are represented in the web client. | [UI](https://re-ao.fyi/js/main.js)  |
| F16 | Chat presentation | Channel colors distinguish public, trade, league, team and other conversations. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is213, r41is229 |

## World and progression

| ID | Feature | What a player encounters | Primary evidence |
| --- | --- | --- | --- |
| F17 | Navigation | World map and minimap coexist with an Angels GO destination list showing monster levels and a teleport control. | [UI](https://re-ao.fyi/js/ui/angelsgo.js)  |
| F18 | Combat feedback | Target health, casting, effects, recovery and death notices communicate combat state. | [UI](https://re-ao.fyi/js/main.js)  |
| F19 | Jobs and equipment | A combat job and production job can belong to one character. A job switch changes gear context. | [UI](https://re-ao.fyi/js/ui/dual_job_r41bo.js)  |
| F20 | Skill progression | Job changes, spell ordering and skill filters appear in change history. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is111, r41is148, r41is212, r41is218 |
| F21 | Quest tracking | Quest log, tracker, objectives, NPC dialogue and reward information connect to wiki entries. | [UI](https://re-ao.fyi/js/main.js)  |
| F22 | Achievements and titles | The team describes account-wide achievements and titles. This differs from rewards tracked per character. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is112 |
| F23 | Level rewards | The launch announcement describes level-up mail. Later notes discuss delivery during hunting and battlefield play. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is46 |
| F24 | Treasure maps | Treasure chests have location restrictions. One patch limits selection to populated World maps. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is52 |
| F25 | Travel after combat | The notes discuss enemies continuing to damage characters after travel and a fix for clearing that interaction. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is31 |

## Dungeons and bosses

| ID | Feature | What a player encounters | Primary evidence |
| --- | --- | --- | --- |
| F26 | Dimensional Rift | The homepage identifies dungeons from Myth Angels Online. The portal groups stages, levels, boss encounters and key requirements. | [Page](https://re-ao.fyi/)  |
| F27 | Rift matchmaking | The portal distinguishes a player's own room, open runs, party runs and cleared rooms. Quick match and new-room actions coexist. | [UI](https://re-ao.fyi/js/ui/mao_dungeons_r41di.js)  |
| F28 | Rift access | Fragment and key counts, difficulty choices, closed stages and future expansion notices are represented. Live restrictions can vary. | [UI](https://re-ao.fyi/js/ui/mao_dungeons_r41di.js)  |
| F29 | Rift encounter cues | A floor circle signals where the party can advance an encounter. The run panel tracks elapsed time and defeated enemies. | [UI](https://re-ao.fyi/js/ui/rift_marks_r41is.js)  |
| F30 | Rift results | The summary separates player kills, bosses, deaths, score and rank from EXP, gold, item rewards and a possible next stage. | [UI](https://re-ao.fyi/js/ui/mao_dungeons_r41di.js)  |
| F31 | Rift contribution | Party participation can include support actions. Patch history discusses stage rewards and eligibility for shared combat EXP separately. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is31, r41is66 |
| F32 | Rift progression | Tokens, material boxes, gem pouches, first-clear incentives and keyed finales link runs to long-term progression. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is98, r41is198, r41is241-248 |
| F33 | Native instances | Separate native dungeon notes describe boss completion, participant rewards and room cleanup after everyone leaves. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is120, r41is121 |
| F34 | Field bosses | Boss eggs, a spawning totem, a hatch countdown and an egg inventory change how players locate fights. | [UI](https://re-ao.fyi/js/ui/boss_eggs_r41er.js)  |
| F35 | Olympus Tower | The client has a dedicated tower countdown display. This alone cannot establish the playable floors. | [UI](https://re-ao.fyi/js/ui/boards_r40.js)  |

## Items and economy

| ID | Feature | What a player encounters | Primary evidence |
| --- | --- | --- | --- |
| F36 | Inventory and storage | Backpack, special bags, warehouse deposits and withdrawals, equipment and disposal share an inventory interface. | [UI](https://re-ao.fyi/js/ui/windows.js)  |
| F37 | Stack handling | The team documents stack splitting and quantity selection, then changes to send only modified inventory state. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is95, r41is96, r41is263 |
| F38 | Gear enhancement | Fusion, amplification, repair, gems, hammers, set bonuses and recipe tooltips are distinct parts of the item experience. | [UI](https://re-ao.fyi/js/main.js)  |
| F39 | Card Book | Card sets, card lists, collection confirmation and star grades appear in the collection interface. | [UI](https://re-ao.fyi/js/ui/cards.js)  |
| F40 | Equipment album | An album window is present alongside achievements and card collection. The exact bonuses remain untested. | [UI](https://re-ao.fyi/js/main.js)  |
| F41 | Star Blessing | Sign storage, a matrix, upgrades, divination, conversion, bingo and exchange share a progression window. | [UI](https://re-ao.fyi/js/ui/stars.js)  |
| F42 | Personal trade | Two participants confirm an exchange. A separate stall interface supports selling and advertising. | [UI](https://re-ao.fyi/js/ui/trade.js)  |
| F43 | Gold exchange | The purchase panel distinguishes carried gold from account Angel Gold and presents daily allowances when applicable. | [UI](https://re-ao.fyi/js/ui/ag_exchange_r41bb.js)  |
| F44 | Mall and gifting | Patch notes describe bulk purchase and gifting. The presence of a mall does not establish real-money sales. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is250 |
| F45 | Activity exchange | The activity board offers exchanges for enhancement materials and mount-related goods. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is151 |

## Production and companions

| ID | Feature | What a player encounters | Primary evidence |
| --- | --- | --- | --- |
| F46 | Gathering | Gathering supports a selected resource and a self-defense option that can return the character to work. | [UI](https://re-ao.fyi/js/ui/angelbaby.js)  |
| F47 | Manufacturing | Recipe visibility, craftable filters, batch production and learned-state filters come up in development history. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is61, r41is241-248 |
| F48 | Producer orders | Order vendors and delivery rewards provide a production progression path alongside crafting. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is37, r41is68 |
| F49 | Cooking | Chef recipes include recovery consumables, giving gathering and production a combat-facing use. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is67 |
| F50 | Pet care | Summoning, pet information, revival and care are separate from the player's equipment. | [UI](https://re-ao.fyi/js/main.js)  |
| F51 | Pet evolution | The evolution preview shows branches and abilities. Players can choose the path ahead of time or clear a choice. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is255 |
| F52 | Pet housing | The Raise-a-Pet Room and house resource gathering appear in separate fixes. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is90, r41is173 |
| F53 | Rides and robots | The wiki lists rides and robots with speed. The home page advertises custom recolors. | [Page](https://re-ao.fyi/wiki#rides)  |
| F54 | Angel Baby | Eight control areas cover active assistance, team behavior, purchasing, resupply and a log. See the dedicated review. | [UI](https://re-ao.fyi/js/ui/angelbaby.js)  |

## Social and housing

| ID | Feature | What a player encounters | Primary evidence |
| --- | --- | --- | --- |
| F55 | Parties and inspection | Group controls, invitations, equipment inspection, player menus and following are present in the client. | [UI](https://re-ao.fyi/js/main.js)  |
| F56 | Relationships | Friends, blocked players, mail and unread indicators support contact outside a party. | [UI](https://re-ao.fyi/js/main.js)  |
| F57 | Marriage | Proposal, relationship status, ring information and separation controls appear in the spouse window. | [UI](https://re-ao.fyi/js/ui/marriage.js)  |
| F58 | Leagues | League creation, badges, membership, duties, notices, storage and territory controls support group organization. | [UI](https://re-ao.fyi/js/ui/league.js)  |
| F59 | League farming | Watering, fertilizing and harvesting are coordinated through a farm work interface. | [UI](https://re-ao.fyi/js/ui/farm.js)  |
| F60 | Housing | Furnishing, moving, rotating, recovering furniture, visitor controls and votes appear in the housing experience. | [UI](https://re-ao.fyi/js/ui/house.js)  |
| F61 | House discovery | Players can look up houses, request entry and view ranking information. | [UI](https://re-ao.fyi/js/ui/housing_area_r41aj.js)  |
| F62 | Rankings | Ranking panels present player, faction and house information. The exact ranking schedule remains unverified. | [UI](https://re-ao.fyi/js/ui/rankings_r40.js)  |

## Competition and events

| ID | Feature | What a player encounters | Primary evidence |
| --- | --- | --- | --- |
| F63 | Faction PvP | The home page advertises persistent faction conflict and a weekly Saturday Totem Battle. Map flags alone cannot tell when combat is allowed. | [Page](https://re-ao.fyi/)  |
| F64 | Totem War | Territorial ownership, fortification, contributions and upgrades are visible. The world map has an ownership overlay. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is132 |
| F65 | Holy Battlefield | Team crystals, gates, statues and personal scores have battlefield-specific displays. | [UI](https://re-ao.fyi/js/ui/battlefield.js)  |
| F66 | League War | Registration, entry, reputation, standings and reward redemption have dedicated views. | [UI](https://re-ao.fyi/js/ui/war.js)  |
| F67 | Angel Arena | A patch lists arena and battlefield restrictions on pets, including a time-dependent Totem War restriction. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is259 |
| F68 | Angel Elementary | The quiz interface contains registration, special items, timed questions, scores and standings. | [UI](https://re-ao.fyi/js/ui/school.js)  |
| F69 | Daily activities | The activity board shows sign-in and online rewards, reset countdowns, event times, locations and exchange options. | [UI](https://re-ao.fyi/js/ui/activities.js)  |
| F70 | Angel Pass and minigames | The client names Angel Pass, Pachinko, roulette, Gomoku, Big Two, Bingo and Othello. Each title's availability remains untested. | [UI](https://re-ao.fyi/js/ui/minigames.js)  |
| F71 | Community milestones | Grand Opening linked adventurer, producer and Rift tickets to personal goals and server-wide meters. This was a launch event. | [Page](https://re-ao.fyi/news#n-2026-11-14-81d689)  |
| F72 | Live announcements | Seasonal announcements, scheduled notices and staff-run events are described separately from permanent game modes. | [Notes](https://re-ao.fyi/api/sitio/news.json) r41is87, r41is88, r41is233 |
| F73 | Redemption and alerts | The activity interface includes code redemption, entry notices and a scrolling announcement area. | [UI](https://re-ao.fyi/js/main.js)  |
