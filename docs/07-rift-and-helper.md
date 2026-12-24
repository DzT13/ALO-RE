# Dimensional Rift, Angel Baby and the MAO connection

[Site guide](05-reao-guide.md) · [Feature catalog](06-feature-catalog.md) · [Project roadmap](04-validation.md)

**Main finding** — RE:AO explicitly presents the Dimensional Rift as a way to play Myth Angels Online dungeons inside its own world. The Rift has its own room and stage experience, yet rewards, item discovery and community events reach beyond it. Angel Baby illustrates a different type of integration. A single player-facing panel coordinates several existing activities.

Build tags below refer to the [published news history](https://re-ao.fyi/api/sitio/news.json). They identify the observations being discussed. Some entries refer to testing, historical balancing or planned changes. The review did not enter any rooms, run a helper, spend currency or verify a live reward.

## 1. How strong is the link to Myth Angels Online?

| Evidence | What it supports | What remains open |
| --- | --- | --- |
| [RE:AO homepage](https://re-ao.fyi/) and [site descriptions](https://re-ao.fyi/site/strings.js) identify MAO dungeons and advertise time, kills, ratings and rewards. | Direct attribution of the dungeon concept and content. | Exact content version and current availability. |
| The introductory comments in the [Rift panel](https://re-ao.fyi/js/ui/mao_dungeons_r41di.js) credit a REMAO adapter and distinguish the portal, keys and AO rewards. | A specific technical relationship beyond similar names or visuals. | How much of the deployed implementation is shared, and which revision it uses. |
| [REMAO architecture](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/docs/ARCHITECTURE.md#L20-L29) and [resource documentation](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/docs/ASSETS.md#L32-L39) acknowledge shared components. | Independent confirmation from the related repository. | Shared component documentation gives no evidence of a common account store or identical rules. |
| [REMAO systems](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/docs/SYSTEMS.md#L13-L19) describes 152 stages. RE:AO build `r41is221` reports an audit of 152 Rift stages. The [maps list](https://re-ao.fyi/api/wiki/maps.json) has 152 blank-expansion records. | The three counts agree. Individual named checks support the same interpretation. | The catalog has no explicit Rift membership or live availability field. |

### Spot checks that make the count meaningful

| Example from RE:AO | Independent clue in the release history |
| --- | --- |
| [Convoluted Hill](https://re-ao.fyi/wiki#maps?id=20010) | `r41is183` names this Rift stage in a report about a confusing floor transition. |
| [Moon Naos](https://re-ao.fyi/wiki#maps?id=20032) | `r41is210` discusses boss appearances and `r41is241-248` describes the reward group. |
| [Whisper House](https://re-ao.fyi/wiki#maps?id=20045) | `r41is209` explicitly discusses this map when describing indoor and roof presentation in the Rift. |
| [Reprobate Ruins](https://re-ao.fyi/wiki#maps?id=20054) | `r41is207` reports a premature end before the last encounter. |

All four have a blank expansion label. By contrast, the map named [Ancient Rift](https://re-ao.fyi/wiki#maps?id=364) belongs to Desolate Sea. Searching map names for the word “Rift” would be a poor way to measure coverage.

**Confidence assessment.** The blank group very likely corresponds to the MAO stage catalog. This remains an inference. The publisher describes an automated audit, including variable results between runs, optional bosses and three unverified cases. It also describes a separate visual comparison of stage maps. A map drawing correctly and a party completing the encounter are different tests. The audit cannot establish 152 successful live runs.

## 2. What a Rift player sees

[Portal and results](https://re-ao.fyi/js/ui/mao_dungeons_r41di.js) · [Encounter cues](https://re-ao.fyi/js/ui/rift_marks_r41is.js) · [Item discovery](https://re-ao.fyi/wiki#items)

| Moment | Public evidence | Why it matters to a player |
| --- | --- | --- |
| Discovery | Grouped stages, suitable levels, boss indicators and key requirements. The portal can show unavailable stages. | Players can judge whether a run is relevant before organizing a group. |
| Access | The portal shows fragment and key holdings, difficulty, expansion availability and room-opening requirements. | A missing resource and a closed expansion are different reasons for being unable to enter. |
| Group formation | A list shows room owner, occupancy, difficulty and status. Players see new, join, quick-match and reset actions. | Friends can choose an existing room. Solo visitors have a matching option. |
| In progress | A movable HUD tracks time and defeated enemies. Floor circles indicate waiting boss encounters. The scene can show barriers and encounter introductions. | Players get a visible cue when walking or interacting matters more than killing another enemy. |
| Completion | The scoreboard distinguishes kills, boss contribution, deaths, score and rank. The reward panel distinguishes gold, EXP and items. | Players can see both performance and payout. |
| Continuing | Results can offer a next stage, explain a missing key or let players leave. | Players understand why a chain can continue or ends here. |
| Outside the instance | A wiki item can identify Rift stages as a source. The launch event accepted Rift tickets alongside other activities. | A player can start with a desired reward and work backward to an activity. |

### What changed during development

| Question | Reported history | Interpretation |
| --- | --- | --- |
| Does every stage require the previous one? | `r41is31` describes relaxing progression locks while preserving expansion and final-key restrictions. The UI still includes a sealed state. | A visible lock message does not prove that rule is always active. |
| Is party credit determined by finishing blows? | `r41is31` and `r41is66` discuss contributions from damage, healing and buffs. They distinguish stage payout from party combat EXP. | Looking only at the kills column understates support roles. |
| Are the rewards identical to MAO? | `r41is98` discusses repeat and first-clear rewards. `r41is198` adds Rift source information to the wiki. `r41is241-248` ties launch dungeons to token groups. | The surrounding economy has its own progression. Old percentages should not be treated as current. |
| Is the full MAO balance preserved? | `r41is106`, `r41is144`, `r41is208` and `r41is214` discuss difficulty, encounter density, monster strength and charm effects. | The host project tunes imported encounters to fit its own combat experience. |
| What caused apparent dead ends? | `r41is183`, `r41is210`, `r41is221`, `r41is241-248`, `r41is251` and `r41is257` cover hidden transitions, missed triggers, visual cues and stalled progression. | The team addressed both actual blockers and players being unable to tell where to go. |

### Three kinds of encounters

**Native instances** have separate notes about participant tokens, entry limitations and cleanup when the last player leaves (`r41is120`, `r41is121`, `r41is125`). **Rift stages** have the MAO attribution and room browser above. **Field bosses** appear separately through the [Boss Eggs wiki](https://re-ao.fyi/wiki#eggs), an egg totem and hatch announcements (`r41is36` and `r41is94`). These are three different player experiences. The wiki's 227 Boss Egg entries do not add 227 dungeon stages.

## 3. Angel Baby as a player-facing system

The [Angel Baby interface](https://re-ao.fyi/js/ui/angelbaby.js) presents eight tabs. The interface distinguishes enabling the helper from choosing an activity. Its status can show combat, gathering, repeat training, resupply or an enabled helper with no activity. Those distinctions help explain why a character appears idle.

| Tab | What the controls cover | A useful question for review |
| --- | --- | --- |
| Combat | Area, preferred enemies, skill choices, companions and boss responses | Can the player see which behavior is active? |
| Assist | Health and resource support, training, revival and assistance for others | Can a player tell training from a combat action? |
| Pet | Pet recovery, recall, teaching and attitude | What happens when an area disallows a pet? |
| Gather | Resource selection, area and defensive interruption | Is it clear when gathering resumes? |
| Others | Team invitations, acceptance, following and teammate aid | Can a player deliberately leave and stay out? |
| Log | Recent helper activity and outcomes | Can the player account for an item that left their inventory? |
| Supply | Return conditions, repair, replenishment, keeping, depositing, selling and discarding | Is the difference between selling and depositing clear before and after the action? |
| Mall | Purchase settings, stock, budget and accumulated spend | Can the player see a spending limit and the effect on shared currency? |

Four release examples clarify how these parts depend on one another.

- **Respect a player's choice.** `r41is109` describes automatic invitations undoing a deliberate departure from a team. A manual exit must take precedence over a convenience setting.
- **Make inventory outcomes legible.** `r41is149` extends supply handling to the backpack. `r41is157` distinguishes tiers. `r41is162` adds a report separating proceeds, deposits, discards and items that could not be processed.
- **Explain an idle state.** `r41is116` describes a return-item problem that could stop combat and leave the player without the expected trip back. An enabled indicator alone cannot explain the interruption.
- **Keep feedback responsive.** `r41is260` describes repeated item-description work during routine combat. `r41is263` reports smaller updates for changed inventory slots. The publisher's measurements apply to its own environment. ALO-RE still needs a baseline.

REMAO [also documents an Angel Baby helper](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/docs/SYSTEMS.md#L64-L65). That supports a feature comparison. No reviewed source identifies the entire RE:AO helper as a direct import from REMAO. RE:AO's [terms](https://re-ao.fyi/terms) distinguish use of the game from unauthorized automation. This review describes the built-in interface only.

## 4. Which other features can be attributed to MAO?

| Feature family | Evidence | Conclusion |
| --- | --- | --- |
| Rift stages, bosses and encounter presentation | Explicit attribution, adapter credit, published tests and named stage matches | Strong MAO connection |
| Browser UI and underlying content tools | REMAO documents a [modern UI in RE:AO's style](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/docs/GAMEPLAY.md#L59-L64) and shared readers. | Influence can run in both directions. |
| Pets, marriage, trading, guilds, party systems, quiz and battlefields | Both projects describe related systems in [REMAO's feature list](https://github.com/frankolivari/REMAO/blob/9a35d7067ba47a8d518618366982067d78eb47c1/docs/SYSTEMS.md#L39-L69) and [RE:AO's interface](https://re-ao.fyi/js/main.js). | Shared concepts. Code origin remains unverified. |
| Secondary production job, community meters, custom recolors and field boss eggs | RE:AO advertises or documents these experiences on its own surfaces. | Treat as RE:AO features without assigning a specific source. |
| REMAO's hero battle mode, guild defense scenario and Taiwanese event instances | Documented on the REMAO side. | No equivalent confirmed by this review of RE:AO. Do not count them as shipped RE:AO features. |

## 5. Lessons for the independent ALO-RE prototype

Keep the current [M1 acceptance criteria](04-validation.md). The most useful takeaway is the set of questions to ask after the basic room works. The following are proposals for original tests, separate from the observed RE:AO behavior.

| Priority | Question for a future milestone | Evidence to collect |
| --- | --- | --- |
| M1 | Can two copies of one room have the same display name and still stay isolated? | T10 with disjoint visible players and independent room revisions. |
| M1 | Does reconnect restore the last accepted state once? | T08–T12 with delayed updates, a lost reply and a restart. |
| M2 | Can a player explain where an item went after a delivery? | A receipt distinguishes accepted, returned and unchanged quantities. A repeated request yields no second reward. |
| M2 | Can two interchangeable-looking items be told apart? | Two original test items share a label. Only the selected instance changes. |
| Later experiment | Can a player discover an original room objective without a guide? | A new tester can identify the goal, active area and completion state using visible text and shape cues. |
| Later experiment | Can players with different roles contribute to a shared goal? | A short original cooperative task recognizes both contributors and shows individual and collective progress separately. |

No copying of RE:AO assets, scripts, proprietary tables or complete game content is needed for those tests. The public evidence does not resolve the underlying license questions in the [source review](01-source-review.md).
