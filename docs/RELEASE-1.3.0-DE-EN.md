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
