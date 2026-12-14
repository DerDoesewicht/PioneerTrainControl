# Pioneer Train Control 1.6.3

[Deutsch](README.de.md) · [Mod page](https://ficsit.app/mod/PioneerTrainControl) · [Release notes](docs/RELEASE-1.6.3-DE-EN.md) · [Report a problem](https://github.com/DerDoesewicht/PioneerTrainControl/issues)

Unload computers, pick up silica and leave the water wagon untouched, all at the same stop. Pioneer Train Control lets you choose the cargo, target and departure conditions for each wagon at each timetable stop.

![A locomotive, a freight car and a tank car at three adjoining 16 m PTC modules](docs/images/1.6.3/platforms.png)

**New in 1.6.3** · Watch a container or tank descend from the overhead bay onto an empty wagon. A full unload lifts it back into the bay. On a partial transfer the body stays on the wagon, and the fluid coupling moves to the tank hatch.

## Set up your first stop

1. Install Pioneer Train Control with Satisfactory Mod Manager. Unlock **Pioneer Train Control** in HUB Tier 6. If you already unlocked it, load your save to receive the added recipes.
2. Build a station and align one platform with each following vehicle. Connect belts or pipes, then open **Rules** on each PTC platform. New outputs start closed.
3. Create the timetable. Open **Train Control** at the station or type `/ptc` in chat. Select the train and stop.
4. Set up each wagon, enable the stop rule and save. Changes take effect on the next docking. Check the **Transport overview** for unmet targets.

| Wagon | Rule at this stop | What happens |
| --- | --- | --- |
| 1 · Freight | Unload computers to 0 **AND** load silica to 1,000 | The wagon delivers all computers, then picks up enough silica to reach 1,000. |
| 2 · Water | **Do nothing** | The water stays aboard. This wagon adds no waiting condition. |

**Ignore** skips the ordinary departure target. **Do nothing** also skips loading, unloading and item targets for that wagon at this stop. Other wagons, minimum waits, timeouts and partner trains still count.

## Build a compact station

Search for **PTC 16 m**. Each module occupies two by two foundations. You can run two stations side by side with their track centres 16 m apart.

| Modules | Options |
| --- | --- |
| 2 stations | Cabin and power connector on the left or right, viewed in the direction of travel |
| 2 freight platforms | Side or bottom belt connections |
| 2 fluid platforms | Side or bottom pipe connections |
| 1 empty platform | Space for another locomotive or a wagon that needs no transfer |

![Train Station 62 above the track on the front of the compact station](docs/images/1.6.3/train-station.png)

The timetable name appears on both ends of the station. Long names scale to fit. Rotate a side platform 180° to face the connections the other way. Check the input and output positions after rotating.

![Side connections on the turquoise fluid platform and the orange freight platform](docs/images/1.6.3/connections.png)

**Bottom connections** sit below the track and face sideways. When you build on flat 1, 2 or 4 m foundations, the connection box adjusts to the thickness. Leave 4 m below for the box plus space for belt lifts or pipes. Rebuild the platform if you change the foundation thickness later.

## Move liquids and gases

Each PTC fluid platform has two separate tanks with **3,200 m³ each** at standard capacity. The left tank feeds the train. The right tank receives deliveries and feeds the outlet pipes. Each tank holds one liquid or gas at a time. The two tanks can hold different products.

![Two 3,200 m³ tanks with water flowing into the left tank at 1,200 m³/min through each inlet](docs/images/1.6.3/fluid-tanks.png)

Here the two inlet pipes deliver **1,200 m³/min each**, for **2,400 m³/min** in total. The loading tank holds 2,301.225 m³ of water and the unloading tank is empty. **Flow** shows the measured rate. The other columns show the connected pipe limit and the PTC port limit. Supply, pipes and available tank space determine the actual rate.

- For an empty wagon, select **Choose liquid or gas**, then set **Full** or **Empty** and a percentage. The wagon view shows the contents in m³.
- To switch products at one stop, choose **Unload → Load** and select two different products. The wagon must empty before it can take the second product. Empty the connected pipe network before changing the product in a tank.
- Open the desired outlets under **Rules**. If a pipe stays empty, check the right tank and the outlet filter first.

## Take cargo from either inventory

A PTC freight platform has **48 slots per direction** at standard capacity. Input belts feed the left inventory. Output belts draw only from the right. Click a stack to take it or choose **Take all** on that side. Anything that does not fit stays in the platform. Access can pause during a transfer.

![6,743 silica in loading storage and 394 computers in unloading storage](docs/images/cargo-output-filter.png)

In this earlier view, 6,743 silica are ready to load and 394 computers are ready to leave by belt. Use **Rules** for the two output filters. **Player inventory & train mode** opens the standard panel for sorting the active side.

**Earlier gameplay demo · 54 seconds · no audio**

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

![Per-item load and unload targets with AND in Pioneer Train Control 1.1.0](docs/images/item-rules.png)

## Item rules that control the transfer

Each solid-freight wagon can have up to **16 different item rows** at a stop.

- **Load** adds the selected item until the wagon reaches its target stock.
- **Unload** removes the selected item until its stock reaches the target. Enter **0** to remove all of it.
- **AND** requires every item target in the wagon.
- **OR** allows any one item target to satisfy the wagon’s item conditions.

Each target specifies the stock that should remain in the wagon. Loading to 150 with 40 already aboard needs 110 more. Unloading to 20 with 150 aboard removes 130.

New item rows limit the actual transfer to their target. Existing **Full / Empty / Amount / Ignore** wagon rules remain available. Their percentage and legacy amount targets control departure, and a native transfer cycle may move more than a partial target.

AND/OR applies within one wagon. Other wagon conditions, minimum waits and partner conditions still apply. OR can permit departure before loading when an unloading target is already satisfied. Use AND for a complete exchange.

Item rows apply to **solid cargo**. For a liquid or gas, select the product and use a percentage target.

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

In **Automatic**, each selected item is checked separately against the loading demand of the selected platform's PTC train. The belt must physically lead to that platform. Choosing a destination does not create a connection.

**Open** allows all items without a filter. **Closed** blocks the output.

**Unassigned items** passes only cargo not explicitly selected on another output. Assigned cargo stays reserved even when its output is closed, the train is absent or its target is already met. This is not overflow for assigned items. No platform or manual item list is required for this mode.

The splitter selects matching items from its shared buffer, so a disallowed item in one fixed output slot does not hide eligible items in another slot. Items are never deleted. A full destination, or an inventory entirely filled with cargo having no eligible route, can still cause backpressure.

![Selecting several items for one splitter output](docs/images/splitter-item-selection.png)

![Selecting a station and its numbered freight platform](docs/images/splitter-platform-selection.png)

<details>
<summary>Splitter mode selection</summary>

![Splitter mode selection in the supplied gameplay test](docs/images/splitter-modes.png)

These screenshots show the available modes before **Unassigned items** was added.

</details>

## Filter the freight platform's belt outputs

Both outputs draw exclusively from the **unloading inventory**. Each output has its own filter.

- **All items** allows any cargo in the unloading inventory.
- **Selected items** lets you search for and select up to 64 item types per output.
- **Closed** stops that belt. New outputs start closed.

Blocked cargo stays in unloading storage. If that inventory fills up, open a matching filter and check downstream belt capacity. **Player inventory & train mode** opens the standard inventory for the current train mode. The train’s item rules control what the wagon loads and unloads.

The station modules, platforms and splitter all appear in the PTC build category.

## Belt and pipe automation

Enable connection automation for the stop to infer a platform's direction from its connections.

| Connected ports | Automatic mode |
| --- | --- |
| Inputs only | Load |
| Outputs only | Unload |
| Inputs and outputs | Keep the existing mode |
| No connections | Keep the existing mode |

Explicit cargo rules take priority. Connection automation alone cannot determine which direction you intend when both sides are connected. Use item rules for an unload→load exchange. Busy platforms are not switched in the middle of an active transfer.

![Loading and unloading policies and belt/pipe automation](docs/images/load-unload.png)

## Depart together

Select a partner train and its stop. PTC creates the reciprocal link, so the partner also points back to the original train. Both linked stops must be at different stations where the trains can dock together. Activate and save both rules before pairing. Partner selection immediately saves both directions.

When both trains satisfy their conditions and minimum waits, PTC releases them together. Signals and route availability still determine when each train physically moves.

Linked stops use an **emergency timeout** instead of the ordinary wagon timeout. A value of **0** waits indefinitely. Emergency expiry or manual release releases the affected train. It does not mark the cargo goals as completed.

![Reciprocal partner settings with emergency timeout](docs/images/synchronized-departure.png)

## See why a train is waiting

The **Transport overview** shows the current station or destination, wagon fill, waiting time, wait reason and last release reason. Search by train name, filter the list or select a train to edit its rules. The overview refreshes about every five seconds.

A linked train may be ready but still waiting for its partner. For example, 195/200 silica with no silica left in the loading platform means the platform needs five more silica.

![Transport overview showing the partner wait and pending item targets](docs/images/transport-overview.png)

## Reuse a setup

**Copy and templates** lets you copy stop rules or save a named template in the world. Rules map by freight-wagon position, so the wagon counts must match. Pasted rules remain a draft until saved. Review their items and targets before applying them.

## Compatibility and feedback

PTC 1.6.3 targets **Satisfactory CL 520140 and later** with SML `^3.12.1`. Use the same PTC version on the server and all clients. Separate inventories and tanks are features of PTC platforms. Standard game platforms keep their original storage.

Back up your save before updating. When upgrading from a single PTC inventory, its mode determines which side keeps the existing stock. Stop the supply before dismantling. PTC includes both solid inventories in the refund. Drain the tanks first if you want to keep their contents.

[Full changelog](CHANGELOG-DE-EN.md)

For a problem report, include the displayed PTC version, game version, log, train/stop rules, filters and wagon/platform stock before and after a transfer. State whether it is single-player or multiplayer. Use the [issue tracker](https://github.com/DerDoesewicht/PioneerTrainControl/issues).

## Network usage

Pioneer Train Control does not contact external web services or collect telemetry. Multiplayer uses Satisfactory's existing game connection for train/station data, cargo status, inventory counts, rules, partner settings, search requests and templates. Rules and templates are stored with the host/server world save. This statement covers the mod itself, not the base game or other mods.

## AI usage

ChatGPT/Codex was used extensively for C++ code, UI, scripts, tests, debugging, translations, documentation and release text. The existing logo was generated with an AI image tool. Gameplay screenshots and the demo video are actual game captures. The mod does not run an AI model, call an AI service or send gameplay data to an AI provider during gameplay.

Created by **Doesewicht**. An unofficial mod for Satisfactory.
