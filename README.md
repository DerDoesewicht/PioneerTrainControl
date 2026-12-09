# Pioneer Train Control 1.3.0

**1.3.0 release preparation:** final Windows/Linux packaging and in-game acceptance of the new Unassigned items mode and milestone update are pending. The screenshots are actual gameplay captures from the preceding test build.

**Your trains. Your rules.**

Choose what each freight wagon loads or unloads at each station, set an individual target for every item, and coordinate departures with a partner train.

[Deutsch](README.de.md) · [Mod page](https://ficsit.app/mod/PioneerTrainControl) · [Report a problem](https://github.com/DerDoesewicht/PioneerTrainControl/issues)

![Per-item load and unload targets with AND in Pioneer Train Control 1.1.0](docs/images/item-rules.png)

**Gameplay demo · 54 seconds · no audio**

https://github.com/user-attachments/assets/ef5a06bd-db2f-4484-967b-cfedde6104e0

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

## Split mixed cargo by destination

The **Train Control Splitter** has independent settings for Left, Centre and Right. Assign a station/platform and select up to **64 items per output** using the searchable checkbox list.

| Output | Mode | Destination | Selected items |
| --- | --- | --- | --- |
| Left | Automatic | Platform 1 | Motor and Silica |
| Centre | Automatic | Platform 2 | Coal and Sulfur |
| Right | Unassigned items | Storage via its belt | All items not assigned to another output |

In **Automatic**, each selected item is checked separately against the loading demand of the selected platform's PTC train. The belt must physically lead to that platform; choosing a destination does not create a connection.

**Open** allows all items without a filter. **Closed** blocks the output.

New in 1.3.0: **Unassigned items** passes only cargo not explicitly selected on another output. Assigned cargo stays reserved even when its output is closed, the train is absent or its target is already met. This is not overflow for assigned items. No platform or manual item list is required for this mode.

The splitter selects matching items from its shared buffer, so a disallowed item in one fixed output slot does not hide eligible items in another slot. Items are never deleted. A full destination, or an inventory entirely filled with cargo having no eligible route, can still cause backpressure.

![Selecting several items for one splitter output](docs/images/splitter-item-selection.png)

![Selecting a station and its numbered freight platform](docs/images/splitter-platform-selection.png)

<details>
<summary>Splitter mode selection</summary>

![Splitter mode selection in the supplied gameplay test](docs/images/splitter-modes.png)

These gameplay captures precede the new Unassigned items option; the option is included in the 1.3.0 source preparation.

</details>

## Filter the freight platform's belt outputs

The **PTC Freight Platform** has a separate filter for each belt output:

- **All items**: allow all cargo.
- **Selected items**: search and tick multiple allowed items, up to 64 per output.
- **Closed**: block the output.

Nonmatching cargo remains in the platform inventory. This filter controls the outgoing belts; the train's item rows still control wagon loading/unloading targets. **Inventory / Platform** opens the standard controls.

The 1.3.0 preparation adds the platform to the existing Tier 6 **Pioneer Train Control** milestone alongside the splitter. Existing purchases receive the new recipe when the world loads. The buildings are grouped in their PTC build-menu category. Interaction and saving checks use a 300 m limit, with line of sight still required for normal interaction.

![Independent multi-item filters on the PTC freight platform](docs/images/cargo-output-filter.png)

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

## What's new in 1.3.0

The Train Control Splitter and PTC Freight Platform add searchable, independent multi-item belt filters. Splitter routes identify station and platform, and the new Unassigned items mode provides a route for otherwise unassigned cargo. The platform joins the splitter's milestone; existing worlds retain their unlocks. The shared-buffer selection fix handles mixed stock without emitting a disallowed item.

[Full release notes](CHANGELOG-DE-EN.md)

## Compatibility and feedback

The 1.3.0 preparation targets **SML ^3.12.1** and uses matching client/server version 1.3.0. Platform filtering, loading and animation have been confirmed in the supplied gameplay tests. The new Unassigned items mode and milestone migration pass portable logic checks but still need final Unreal builds and in-game validation, including the Linux dedicated server.

For a problem report, include the displayed PTC version, game version, log, train/stop rules, filters and wagon/platform stock before and after a transfer. State whether it is single-player or multiplayer. Use the [issue tracker](https://github.com/DerDoesewicht/PioneerTrainControl/issues).

## Network usage

Pioneer Train Control does not contact external web services or collect telemetry. Multiplayer uses Satisfactory's existing game connection for train/station data, cargo status, rules, partner settings, search requests and templates. Rules and templates are stored with the host/server world save. This statement covers the mod itself, not the base game or other mods.

## AI usage

ChatGPT/Codex was used extensively for C++ code, UI, scripts, tests, debugging, translations, documentation and release text. The existing logo was generated with an AI image tool. Gameplay screenshots and the demo video are actual game captures. The mod does not run an AI model, call an AI service or send gameplay data to an AI provider during gameplay.

Created by **Doesewicht**. An unofficial mod for Satisfactory.

