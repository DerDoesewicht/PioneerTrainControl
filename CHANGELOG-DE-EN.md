# Pioneer Train Control 1.6.3

## English

### New in 1.6.3

- On compact freight and fluid platforms, the hoist lowers a container or tank from the overhead bay onto an empty wagon. When the wagon unloads completely, the hoist lifts the body back into the bay.
- During a partial transfer, the existing container or tank stays on the wagon. The fluid coupling moves to the tank hatch. If the operation stops early, the empty hoist retracts.
- Both side and bottom variants use the new animation. The fluid bay also has two supply pipes above the track. Transfer amounts, departure rules and connection positions are unchanged from 1.6.2.

### Also included since 1.4.0

- **1.5.0** added PTC fluid platforms with independent loading and unloading tanks, outlet filters and support for liquids and gases.
- **1.6.0** added seven compact 16 m modules. Choose a left or right station, freight or fluid platforms with side or bottom connections, or an empty platform.
- **1.6.1** added station names at both ends, improved placement checks and raised PTC fluid connections to 1,200 m³/min per port. The tank view shows actual flow per pipe. You can take stacks from either freight inventory. Output belts draw from unloading storage, and dismantling accounts for solid cargo in both inventories.
- **1.6.2** added **Do nothing** per wagon and stop. It skips both transfers and that wagon’s departure targets. PTC rechecks late wagon assignments, identifies wagons still waiting, shows tank contents in m³ and scales stack counts to fit.

Back up your save and install the same PTC version on the server and all clients.

---

## Deutsch

### Neu in 1.6.3

- Auf kompakten Fracht- und Flüssigkeitsplattformen senkt der Greifer Container oder Tank aus dem Schacht auf den leeren Waggon. Beim vollständigen Entladen hebt er den Behälter wieder in den Schacht.
- Bei einem Teiltransfer bleibt der Behälter auf dem Waggon. Die Rohrkupplung fährt zum Tankdeckel. Bei einem Abbruch fährt der leere Greifer zurück.
- Die Animation gilt für seitliche und untere Anschlüsse. Über dem Schacht der Flüssigkeitsplattform verlaufen zwei Zuleitungen. Transfermengen, Abfahrtsregeln und Anschlusspositionen bleiben gegenüber 1.6.2 unverändert.

### Ebenfalls enthalten seit 1.4.0

- **1.5.0** führte PTC-Flüssigkeitsplattformen mit getrennten Tanks zum Beladen und Entladen sowie Ausgangsfiltern für Flüssigkeiten und Gase ein.
- **1.6.0** ergänzte sieben kompakte 16-m-Module. Zur Wahl stehen Bahnhöfe mit Kabine links oder rechts, Fracht- und Flüssigkeitsplattformen mit seitlichen oder unteren Anschlüssen sowie eine Leerplattform.
- **1.6.1** brachte Bahnhofsnamen an beiden Stirnseiten, verbesserte die Bodenprüfung und erhöhte das PTC-Limit auf 1’200 m³/min pro Rohranschluss. Die Tankansicht zeigt den tatsächlichen Durchfluss je Rohr. Aus beiden Frachtlagern lassen sich Stapel entnehmen. Ausgangsbänder greifen auf das Entladelager zu. Beim Abbau werden Feststoffe aus beiden Lagern berücksichtigt.
- **1.6.2** ergänzte **Nichts machen** pro Waggon und Halt. Damit entfallen beide Transferrichtungen und die Abfahrtsziele dieses Waggons. PTC prüft verspätete Waggonzuordnungen erneut, nennt wartende Waggons, zeigt Tankinhalte in m³ und passt Stapelzahlen an die verfügbare Breite an.

Sichere deinen Spielstand und installiere auf Server und Clients dieselbe PTC-Version.

[In-game screenshots · Bilder aus dem Spiel](docs/RELEASE-1.6.3-DE-EN.md)

---

# Pioneer Train Control 1.4.0

## Deutsch

- Die PTC-Frachtplattform für Feststoffe erhält getrennte Inventare zum Beladen und Entladen mit jeweils 48 Plätzen bei Standardgrösse.
- Beide Eingänge versorgen das Beladeinventar. Die Ausgangsfilter greifen nur auf das Entladeinventar zu, auch wenn auf beiden Seiten dasselbe Item liegt.
- Die Plattform öffnet direkt mit beiden Inventaren. Du siehst freie Plätze, Item-Symbole und Stapelgrössen.
- **Regeln** öffnet die Ausgangsfilter. Mit **Esc** kehrst du zu den Inventaren zurück. **Spielerinventar & Zugmodus** öffnet die Standardansicht für manuelle Transfers.
- Der bisherige Plattformmodus bestimmt, welches Inventar den vorhandenen Bestand übernimmt. Das zweite startet leer. Sichere deinen Spielstand vor dem Update.
- Stoppe vor dem Abbau die Zufuhr und leere beide Inventare. Die normalen Fracht- und Flüssigplattformen bleiben unverändert.
- Installiere **1.4.0** auf dem Server und allen Clients.

## English

- Each PTC solid freight platform now has separate loading and unloading inventories with 48 slots each at standard capacity.
- Both input belts feed the loading inventory. Both output filters draw only from the unloading inventory, even when the two inventories hold the same item.
- The platform opens with both inventories side by side, including empty slots, item icons and stack counts.
- **Rules** opens the output filters. Press **Esc** to return to both inventories. **Player inventory & train mode** opens the standard panel for manual transfers.
- Existing stock stays on the side selected by the previous platform mode. The other inventory starts empty. Back up your save before updating.
- Stop the input belts and empty both inventories before dismantling. Standard freight and fluid platforms keep their existing behavior.
- Install **1.4.0** on the server and all clients.

[Plattform im Spiel · In-game screenshot](docs/RELEASE-1.4.0-DE-EN.md)

---

# Pioneer Train Control 1.3.0 — Release preparation / Releasevorbereitung

## Deutsch

- Train Control Splitter mit unabhängigem Modus, Bahnhof/Plattform und bis zu 64 Items je Ausgang.
- PTC-Frachtplattform mit unabhängigen Bandausgangsfiltern: alle, ausgewählte Items oder gesperrt.
- Suche in der Itemauswahl und gespeicherte Mehrfachauswahl.
- Neuer Splittermodus **Nicht zugeordnet**: gibt nur Items frei, die keinem anderen Ausgang ausdrücklich zugewiesen sind. Zugeordnete Ware bleibt unabhängig vom aktuellen Zugbedarf reserviert.
- Passende Splitterware wird im gemeinsamen Inventar gesucht; ein unpassendes Item in einem festen Ausgangsplatz verdeckt keine passenden Items in anderen Plätzen.
- Plattformrezept als zusätzliche Belohnung im gemeinsamen PTC-Meilenstein; Migration bestehender Käufe und Erhalt bisheriger Testwelt-Freischaltungen.
- Bedien- und Speicherentfernung für die PTC-Gebäude: 300 m. Normale Interaktion benötigt weiterhin freie Sicht.
- Versionsanzeige und Client-/Server-Version auf 1.3.0 vereinheitlicht; neue Spielaufnahmen für die Dokumentation.

## English

- Train Control Splitter with independent mode, station/platform and up to 64 items per output.
- PTC Freight Platform with independent belt-output filters: all, selected items or closed.
- Searchable item selection and saved multi-item choices.
- New **Unassigned items** splitter mode passes only cargo not explicitly assigned to another output. Configured cargo stays reserved independently of current train demand.
- Matching splitter cargo is selected from shared inventory; a disallowed item in a fixed output slot no longer hides matching stock in another slot.
- Platform recipe added to the shared PTC milestone, with existing-purchase migration and preservation of legacy test-world access.
- PTC building interaction/save distance: 300 m. Normal interaction still needs line of sight.
- In-game badge and client/server version aligned to 1.3.0; refreshed gameplay documentation images.

## Validation / Prüfung

Portable C++20/UBSan regression checks cover native-boundary fixture extraction, preview, all output slots, nonmatching-item preservation, multi-item selection and unassigned-route exclusions. Patch-plan checks cover FLOW3/FLOW4 baselines, repeat installs, CRLF and rejection of unknown changes. Editor milestone logic is checked without claiming an Unreal run.

The user confirmed platform filtering, loading and animation in gameplay. The newly added unassigned routing and milestone changes still require Windows/Unreal build, packaging and in-game checks on client and Linux server. No compiled release asset or completed multiplayer acceptance is claimed by this draft.

---

# Pioneer Train Control 1.1.0

## Deutsch

### Neu

- Train-Control-Tab im Bahnhofsfenster mit passendem Stationskontext.
- Itemregeln je Zug, Halt und Waggon: Beladen oder Entladen, eigene Zielmenge je Item und zusätzliche Itemzeilen.
- UND-/ODER-Verknüpfung der Itemziele je Waggon.
- Entladen und danach Beladen desselben Waggons während eines Halts.
- Gegenseitige Partnerauswahl und gemeinsame Abfahrt, sobald die gekoppelten Bedingungen erfüllt sind.
- Band-/Rohrautomatik für eindeutige Anschlussrichtungen; explizite Frachtregeln haben Vorrang.

### Korrekturen

- Begrenzte Itemtransfers quittieren ihren abgearbeiteten Auftrag. Dadurch kann der native Dockablauf nach der Warenbewegung weiterlaufen, statt die Frachtplattform in WaitingForTransfer zu halten.
- Ziele begrenzen die tatsächlich bewegte Menge. Bestehende native Filter und die Frachtsicherung bleiben wirksam.
- Leere Waggons, gespeicherte Besuche und verwaiste Transferaufträge werden berücksichtigt; eine unklare Zuordnung bleibt gesperrt.
- Wechsel zwischen Zügen und Fahrplanhalten sowie Bearbeitungszustand der Itemregeln korrigiert.
- C4456-Variablenverschattung korrigiert; entsprechender Compilercheck enthalten.

### Release-Bereinigung

- Ausführliche Transfer-, periodische Zustands- und Layoutdiagnosen entfernt, einschließlich zugehöriger Diagnoseabfragen und Diagnosezeitstempel.
- Sichtbare Status-/Sperrgründe, Startmeldungen und gezielte Warnungen bleiben erhalten.
- VersionName/SemVersion/RemoteVersionRange: 1.1.0. Internes Version-Feld: 1.

## English

### Added

- Train Control tab in the station window, opening the matching station context.
- Per-train, per-stop and per-wagon item rows with load/unload direction and individual stock targets.
- AND/OR matching for item goals within each wagon.
- Unload then load the same wagon during one stop.
- Reciprocal partner selection and coordinated departure once linked conditions are met.
- Belt/pipe automation for unambiguous connection directions; explicit cargo rules take priority.

### Fixed

- Bounded item transfers acknowledge their completed request, allowing native docking to progress instead of leaving the cargo platform stuck in WaitingForTransfer.
- Item targets limit actual moved quantities while native filters and cargo protection remain effective.
- Empty wagons, saved visits and orphaned requests are handled; uncertain mappings remain blocked.
- Train/stop selection and item-rule editing state corrected.
- C4456 local-variable shadowing corrected and covered by a compiler check.

### Release cleanup

- Removed verbose transfer, periodic lifecycle and layout diagnostics, including their diagnostic reads and timestamps.
- Retained visible status/block reasons, startup messages and targeted warnings.
- VersionName/SemVersion/RemoteVersionRange: 1.1.0. Internal Version field: 1.

## Validation / Prüfung

The user confirmed rc.11 in game. Its supplied runtime log demonstrates repeated unload→load cycles and synchronized departures. Release cleanup passes all eight portable suites. The final Unreal/Shipping build and multiplayer are not locally validated; see VALIDATION-DE-EN.md.

