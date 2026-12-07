

https://github.com/user-attachments/assets/ef5a06bd-db2f-4484-967b-cfedde6104e0



https://github.com/user-attachments/assets/b1cf0e54-8976-45df-b3bc-9fa87e5be992



https://github.com/user-attachments/assets/559ee9fa-f7d2-4e48-aaa2-1b24a0ee0dce

# Pioneer Train Control 1.1.0

**Your trains. Your rules.**

Choose what each freight wagon loads or unloads at each station, set an individual target for every item, and coordinate departures with a partner train.

[Deutsch](README.de.md) · [Mod page](https://ficsit.app/mod/PioneerTrainControl) · [Report a problem](https://github.com/DerDoesewicht/PioneerTrainControl/issues)

![Per-item load and unload targets with AND in Pioneer Train Control 1.1.0](docs/images/item-rules.png)

[Watch the gameplay demo — 54 seconds, silent MP4](docs/media/train-control-demo.mp4)

## One wagon. Two jobs. One stop.

Unload motors, then load silica into the same wagon without sending the train around for another stop. Add an item row for each cargo, choose **Load** or **Unload**, enter its target and use **AND** to require the whole exchange.

| Stop | Item | Action | Target in the wagon |
| --- | --- | --- | --- |
| Motor | Silica | Unload | 0 remaining |
| Motor | Motor | Load | 150 |
| Silica | Motor | Unload | 0 remaining |
| Silica | Silica | Load | 200 |

Use AND at both stops for this example. Each stop has its own rules, and another train can use different rules at the same station. Unloading completes before loading begins in the same wagon. The platform still needs incoming stock, outgoing capacity and suitable connections.

## Item rules that control the transfer

Each solid-freight wagon can have up to **16 different item rows** at a stop.

- **Load:** transfer the selected item up to its target stock in the wagon.
- **Unload:** transfer it out until the configured remaining stock is reached; **0** means empty that item.
- **AND:** all item targets in this wagon must be satisfied.
- **OR:** any item target in this wagon may satisfy its item conditions.

Targets are stock levels, not an additional quantity per visit. Loading to 150 with 40 already aboard needs 110 more. Unloading to 20 with 150 aboard removes 130.

New item rows limit the actual transfer to their target. Existing **Full / Empty / Amount / Ignore** wagon rules remain available; their percentage and legacy amount targets control departure, and a native transfer cycle may move more than a partial target.

AND/OR applies within one wagon. Other wagon conditions, minimum waits and partner conditions still apply. OR can permit departure before loading when an unloading target is already satisfied—use AND for a complete exchange.

Item rows currently support **solid cargo**. They do not provide multiple fluid types or fluid quantities in one wagon.

## Cargo protection

PTC checks the wagon/platform assignment and cargo at the actual transfer. It selects the configured items and respects native filters. Invalid cargo or an uncertain assignment blocks the transfer and shows a reason in the UI. A platform containing several relevant items is not a request to load all of them.

PTC does not create stock or bypass available inventory space. Missing cargo or a full receiving inventory means waiting.

## Open Train Control from the station

Use the **Train Control** tab beside **Station** and **Timetable** to open the station context. You can also enter **`/ptc`** or **`/traincontrol`** in the game chat.

Select a train and timetable stop, configure the wagon rows, enable the rule and **Save changes**. Changes to an active visit apply on the next docking. Close with **Esc**.

The interface follows the game's **German or English** language.

![Train Control tab in the station window](docs/images/station-tab.png)

## Belt and pipe automation

Enable connection automation for the stop to infer a platform's direction from its connections.

| Connected ports | Automatic mode |
| --- | --- |
| Inputs only | Load |
| Outputs only | Unload |
| Inputs and outputs | Keep the existing mode |
| No connections | Keep the existing mode |

Explicit cargo rules take priority. Connection automation alone cannot determine which direction you intend when both sides are connected; use item rules for an unload→load exchange. Busy platforms are not switched in the middle of an active transfer.

![Loading and unloading policies and belt/pipe automation](docs/images/load-unload.png)

## Depart together

Select a partner train and its stop. PTC creates the reciprocal link, so the partner also points back to the original train. Both linked stops must be at different stations where the trains can dock together. Activate and save both rules before pairing; partner selection immediately saves both directions.

When both trains satisfy their conditions and minimum waits, PTC releases them together. Signals and route availability still determine when each train physically moves.

Linked stops use an **emergency timeout** instead of the ordinary wagon timeout. A value of **0** waits indefinitely. Emergency expiry or manual release releases the affected train; it does not mark the cargo goals as completed.

![Reciprocal partner settings with emergency timeout](docs/images/synchronized-departure.png)

## See why a train is waiting

The **Transport overview** shows the current station or destination, wagon fill, waiting time, wait reason and last release reason. Search by train name, filter the list or select a train to edit its rules. The overview refreshes about every five seconds.

A linked train may be ready but still waiting for its partner. For example, 195/200 silica with no silica left in the loading platform is a supply shortage: supply the missing five items.

![Transport overview showing the partner wait and pending item targets](docs/images/transport-overview.png)

## Reuse a setup

**Copy and templates** lets you copy stop rules or save a named template in the world. Rules map by freight-wagon position, so the wagon counts must match. Pasted rules remain a draft until saved; review their items and targets before applying them.

## Quick start

1. Install the compiled mod with Satisfactory Mod Manager. A source/build ZIP is for development and must be built and packaged first.
2. Create the train's timetable and connect the freight platforms to stock and storage.
3. Open the station's Train Control tab or use `/ptc`.
4. Select the train and stop. Add each solid item, direction and target.
5. Choose AND for unloading and loading in one visit. Enable the rule and save.
6. Start the next docking and check the transport overview.

## What's new in 1.1.0

Per-item targets and AND/OR, unload→load exchanges, the station tab, connection automation and reciprocal partner selection. Completed bounded transfers now acknowledge their pending request, allowing the native docking sequence to continue. The release removes verbose periodic/transfer diagnostics while retaining visible wait reasons and targeted warnings.

[Full release notes](CHANGELOG-DE-EN.md)

## Compatibility and feedback

The 1.1.0 descriptor requires **SML ^3.12.1**. Repeated item exchanges and synchronized departures were confirmed in the supplied single-player test. Multiplayer/dedicated-server and broader fluid scenarios have not completed runtime validation for this build. The descriptor still marks the mod as beta.

For a problem report, include the displayed PTC version, game version, log, train/stop rules, filters and wagon/platform stock before and after a transfer. State whether it is single-player or multiplayer. Use the [issue tracker](https://github.com/DerDoesewicht/PioneerTrainControl/issues).

## Network usage

Pioneer Train Control does not contact external web services or collect telemetry. Multiplayer uses Satisfactory's existing game connection for train/station data, cargo status, rules, partner settings, search requests and templates. Rules and templates are stored with the host/server world save. This statement covers the mod itself, not the base game or other mods.

## AI usage

ChatGPT/Codex was used extensively for C++ code, UI, scripts, tests, debugging, translations, documentation and release text. The existing logo was generated with an AI image tool. Gameplay screenshots and the demo video are actual game captures. The mod does not run an AI model, call an AI service or send gameplay data to an AI provider during gameplay.

Created by **Doesewicht**. An unofficial mod for Satisfactory.
