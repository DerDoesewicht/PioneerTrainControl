# Pioneer Train Control 1.3.0

**Releasevorbereitung 1.3.0:** Abschließende Windows-/Linux-Paketierung und Spielabnahme des neuen Modus Nicht zugeordnet sowie der Meilensteinergänzung stehen aus. Die Screenshots sind echte Aufnahmen des vorherigen Teststands.

**Deine Züge. Deine Regeln.**

Lege für jeden Zug, Halt und Waggon fest, welche Ware geladen oder entladen wird. Bestimme eigene Zielmengen je Item und koordiniere die Abfahrt mit einem Partnerzug.

[English](README.md) · [Mod-Seite](https://ficsit.app/mod/PioneerTrainControl) · [Problem melden](https://github.com/DerDoesewicht/PioneerTrainControl/issues)

![Itemziele für Beladen und Entladen mit UND in Pioneer Train Control 1.1.0](docs/images/item-rules.png)

**Gameplay-Demo · 54 Sekunden · ohne Ton**

https://github.com/user-attachments/assets/ef5a06bd-db2f-4484-967b-cfedde6104e0


## Ein Waggon. Zwei Aufgaben. Ein Halt.

Motoren entladen und anschließend Silica in denselben Waggon laden, während der Zug am Bahnhof bleibt. Ergänze für jede Ware eine Itemzeile, wähle **Beladen** oder **Entladen**, setze die Zielmenge und verwende **UND** für den vollständigen Austausch.

| Halt | Item | Aktion | Zielbestand im Waggon |
| --- | --- | --- | --- |
| Motor | Quarzsand / Silica | Entladen | 0 Rest |
| Motor | Motor | Beladen | 150 |
| Silica | Motor | Entladen | 0 Rest |
| Silica | Quarzsand / Silica | Beladen | 200 |

In diesem Beispiel gilt an beiden Halten UND. Jeder Halt hat eigene Regeln; ein anderer Zug kann dieselbe Station mit anderen Regeln nutzen. Im selben Waggon wird zuerst der Entladezyklus beendet und danach beladen. Vorrat, Platz und passende Anschlüsse müssen vorhanden sein.

## Itemregeln steuern den Transfer

Pro Feststoffwaggon und Halt sind bis zu **16 unterschiedliche Itemzeilen** möglich.

- **Beladen:** das ausgewählte Item bis zum Zielbestand im Waggon laden.
- **Entladen:** das Item bis zum eingestellten Restbestand entladen; **0** bedeutet vollständig entladen.
- **UND:** alle Itemziele dieses Waggons müssen erfüllt sein.
- **ODER:** eines der Itemziele dieses Waggons genügt.

Die Menge ist ein Bestand, keine zusätzliche Ladung je Besuch. Bei Ziel 150 und bereits 40 Stück werden noch 110 geladen. Bei Restziel 20 und 150 Stück werden 130 entladen.

Neue Itemzeilen begrenzen die tatsächlich übertragene Menge. Die bisherigen Regeln **Voll / Leer / Menge / Ignorieren** bleiben verfügbar. Deren Prozent- und bisherige Mengenziele bestimmen die Abfahrt; ein nativer Transferzyklus kann einen Teilzielwert überschreiten.

UND/ODER gilt innerhalb eines Waggons. Weitere Waggonziele, Mindestwartezeit und Partnerbedingungen bleiben zusätzlich gültig. ODER kann die Abfahrt vor dem Beladen erlauben, wenn ein Entladeziel bereits erfüllt ist. Für einen vollständigen Austausch UND verwenden.

Itemzeilen unterstützen derzeit **Feststoffe**. Sie bieten keine Mehrfach-Flüssigkeitsregeln oder Flüssigkeitsmengen pro Waggon.

## Schutz vor falscher Fracht

PTC prüft beim tatsächlichen Transfer die Zuordnung von Waggon und Plattform sowie die Fracht. Es wählt konfigurierte Items aus und berücksichtigt native Filter. Ungültige Ware oder eine unklare Zuordnung sperrt den Transfer; der Grund erscheint in der Oberfläche. Mehrere relevante Items in einer Plattform bedeuten nicht, dass alle geladen werden.

Fehlende Ware oder fehlender Platz führt zum Warten. PTC erzeugt keine Waren und umgeht keine Inventarkapazität.

## Direkt am Bahnhof öffnen

Der Tab **Train Control** neben **Bahnhof** und **Fahrplan** öffnet die passende Stationsansicht. Alternativ funktioniert **`/ptc`** oder **`/traincontrol`** im Spielchat.

Zug und Fahrplanhalt auswählen, Waggonregeln bearbeiten, aktivieren und **Änderungen speichern**. Änderungen an einem laufenden Besuch gelten beim nächsten Andocken. Mit **Esc** schließen.

Die Oberfläche folgt der Spielsprache **Deutsch oder Englisch**.

![Train-Control-Tab im Bahnhofsfenster](docs/images/station-tab.png)

## Gemischte Fracht nach Ziel verteilen

Der **Train Control Splitter** hat unabhängige Einstellungen für Links, Mitte und Rechts. Weise jedem Ausgang einen Bahnhof mit Plattform zu und wähle über die durchsuchbare Checkboxliste bis zu **64 Items pro Ausgang** aus.

| Ausgang | Modus | Ziel | Ausgewählte Items |
| --- | --- | --- | --- |
| Links | Automatisch | Plattform 1 | Motor und Silica |
| Mitte | Automatisch | Plattform 2 | Kohle und Schwefel |
| Rechts | Nicht zugeordnet | Lager über das angeschlossene Band | Alle keinem anderen Ausgang zugeordneten Items |

Im Modus **Automatisch** wird jedes ausgewählte Item einzeln gegen den Ladebedarf des PTC-Zugs an der zugeordneten Plattform geprüft. Das Band muss tatsächlich zu dieser Plattform führen; die Auswahl stellt keine Verbindung her.

**Offen** lässt alle Items ungefiltert passieren. **Geschlossen** sperrt den Ausgang.

Neu in 1.3.0: **Nicht zugeordnet** lässt nur Ware passieren, die an keinem anderen Ausgang ausdrücklich ausgewählt ist. Zugeordnete Ware bleibt auch bei einem geschlossenen Ausgang, ohne Zug oder nach Erreichen des Ziels reserviert. Dies ist keine Überlaufregel für zugeordnete Items. Eine Plattform- oder eigene Itemauswahl ist für diesen Modus nicht nötig.

Passende Ware wird im gemeinsamen Splitterinventar gesucht. Ein unpassendes Item im festen Ausgangsplatz verdeckt dadurch nicht länger passende Ware in anderen Plätzen. Items werden nicht gelöscht. Volle Ziele oder ein vollständig mit nicht weiterleitbarer Ware gefülltes Inventar können weiterhin Rückstau verursachen.

![Mehrere Items für einen Splitterausgang auswählen](docs/images/splitter-item-selection.png)

![Bahnhof und nummerierte Frachtplattform auswählen](docs/images/splitter-platform-selection.png)

<details>
<summary>Ausgangsmodus auswählen</summary>

![Modusauswahl im bereitgestellten Spieltest](docs/images/splitter-modes.png)

Diese Spielaufnahmen entstanden vor der neuen Option Nicht zugeordnet. Die Option ist in der Quellcode-Vorbereitung für 1.3.0 enthalten.

</details>

## Bandausgänge der Frachtplattform filtern

Die **PTC-Frachtplattform** bietet pro Bandausgang einen eigenen Filter:

- **Alle Items**: sämtliche Ware freigeben.
- **Ausgewählte Items**: suchen und mehrere Items ankreuzen, bis zu 64 je Ausgang.
- **Gesperrt**: den Ausgang schließen.

Nicht passende Ware bleibt im Plattforminventar. Dieser Filter steuert die ausgehenden Bänder; die Itemzeilen des Zugs bestimmen weiterhin die Lade-/Entladeziele des Waggons. **Inventar / Plattform** öffnet die normalen Bedienelemente.

Die Vorbereitung für 1.3.0 ergänzt die Plattform neben dem Splitter im bestehenden Tier-6-Meilenstein **Pioneer Train Control**. Bereits gekaufte Meilensteine erhalten das neue Rezept beim Laden des Spielstands. Beide Gebäude sind ihrer PTC-Baumenükategorie zugeordnet. Bedien- und Speicherprüfungen verwenden 300 m; für die normale Interaktion bleibt freie Sicht erforderlich.

![Unabhängige Mehrfachfilter der PTC-Frachtplattform](docs/images/cargo-output-filter.png)

## Band- und Rohrautomatik

Aktiviere die Anschlussautomatik für den Halt, damit PTC die Richtung aus eindeutigen Anschlüssen ableitet.

| Angeschlossene Ports | Automatischer Modus |
| --- | --- |
| Nur Eingänge | Beladen |
| Nur Ausgänge | Entladen |
| Eingänge und Ausgänge | Bestehenden Modus behalten |
| Keine Anschlüsse | Bestehenden Modus behalten |

Explizite Frachtregeln haben Vorrang. Bei beidseitigen Anschlüssen kann die Automatik allein die gewünschte Richtung nicht bestimmen. Für Entladen→Beladen Itemregeln verwenden. Eine beschäftigte Plattform wird nicht mitten im Transfer umgeschaltet.

![Lade- und Entladerichtlinien mit Band-/Rohrautomatik](docs/images/load-unload.png)

## Gemeinsam abfahren

Wähle einen Partnerzug und dessen Halt. PTC setzt die Verbindung automatisch gegenseitig. Beide Halte müssen an unterschiedlichen Stationen liegen, damit beide Züge gleichzeitig andocken können. Beide Regeln vor dem Koppeln aktivieren und speichern; die Partnerwahl speichert beide Richtungen sofort.

Sind bei beiden Zügen die Bedingungen und Mindestwartezeiten erfüllt, gibt PTC beide frei. Signale und freie Fahrwege bestimmen weiterhin, wann die Züge tatsächlich losfahren.

Gekoppelte Halte verwenden einen **Notfall-Timeout** anstelle des normalen Waggon-Timeouts. **0** bedeutet unbegrenzt warten. Ein Notfall-Timeout oder eine manuelle Freigabe gibt den betroffenen Zug frei, ohne seine Frachtziele als erfüllt zu markieren.

![Gegenseitige Partnerwahl und Notfall-Timeout](docs/images/synchronized-departure.png)

## Wartegründe erkennen

Die **Transportübersicht** zeigt Station oder Ziel, Füllstand, Wartezeit, aktuellen Wartegrund und letzten Freigabegrund. Suche nach Zugnamen, filtere die Liste oder wähle einen Zug zum Bearbeiten. Aktualisierung etwa alle fünf Sekunden.

Ein fertiger Zug kann auf seinen Partner warten. Beispiel: 195/200 Silica bei leerem Silica-Vorrat in der Ladeplattform bedeutet, dass noch fünf Stück nachgeliefert werden müssen.

![Transportübersicht mit Partnerwartezeit und offenen Itemzielen](docs/images/transport-overview.png)

## Regeln wiederverwenden

Mit **Kopieren und Vorlagen** kopierst du Haltregeln oder speicherst eine benannte Vorlage in der Welt. Die Zuordnung erfolgt nach der Position des Frachtwaggons; die Waggonanzahl muss übereinstimmen. Eingefügte Regeln bleiben bis zum Speichern ein Entwurf. Items und Zielmengen vor dem Speichern prüfen.

## Schnellstart

1. Die kompilierte Mod mit dem Satisfactory Mod Manager installieren. Ein Quell-/Baupaket muss zuvor gebaut und paketiert werden.
2. Fahrplan anlegen und Frachtplattformen mit Vorrat und Lager verbinden.
3. Train-Control-Tab öffnen oder `/ptc` eingeben.
4. Zug und Halt wählen. Feststoff-Items mit Richtung und Zielmenge hinzufügen.
5. Für Entladen und Beladen am selben Halt UND wählen, Regel aktivieren und speichern.
6. Den nächsten Dockvorgang beginnen und die Transportübersicht prüfen.

## Neu in 1.3.0

Train Control Splitter und PTC-Frachtplattform ergänzen durchsuchbare, unabhängige Mehrfachfilter für Bänder. Splitterrouten zeigen Bahnhof und Plattform; Nicht zugeordnet bietet eine Route für sonst nicht zugewiesene Ware. Die Plattform kommt in den gemeinsamen Meilenstein, bestehende Freischaltungen bleiben erhalten. Die korrigierte Auswahl im gemeinsamen Inventar verarbeitet gemischten Bestand, ohne unzulässige Items auszugeben.

[Vollständiger Changelog](CHANGELOG-DE-EN.md)

## Kompatibilität und Rückmeldungen

Die Vorbereitung für 1.3.0 setzt **SML ^3.12.1** voraus; Client und Server verwenden beide 1.3.0. Plattformfilter, Beladung und Animation wurden in den bereitgestellten Spieltests bestätigt. Der neue Modus Nicht zugeordnet und die Meilensteinmigration bestehen portable Logikprüfungen; abschließende Unreal-Builds und Spieltests einschließlich Linux-Server stehen noch aus.

Bitte bei Fehlern PTC-Version, Spielversion, Log, Regeln, Filter sowie Waggon-/Plattformbestände vor und nach dem Transfer angeben. Einzelspieler oder Multiplayer dazuschreiben. [Problem melden](https://github.com/DerDoesewicht/PioneerTrainControl/issues).

## Netzwerkverwendung

Pioneer Train Control kontaktiert keine externen Webdienste und sammelt keine Telemetrie. Im Multiplayer wird die bestehende Spielverbindung für Zug-/Stationsdaten, Frachtstatus, Regeln, Partner, Suchanfragen und Vorlagen verwendet. Regeln und Vorlagen werden im Spielstand des Hosts/Servers gespeichert. Diese Aussage betrifft die Mod selbst, nicht das Spiel oder andere Mods.

## KI-Verwendung

ChatGPT/Codex wurde umfangreich für C++-Code, Oberfläche, Skripte, Tests, Fehlersuche, Übersetzungen, Dokumentation und Releasetexte verwendet. Das bestehende Logo wurde mit einem KI-Bildwerkzeug erstellt. Gameplay-Screenshots und Demo-Video sind echte Spielaufnahmen. Die Mod führt im Spiel keine KI aus, ruft keinen KI-Dienst auf und sendet keine Spieldaten an einen KI-Anbieter.

Von **Doesewicht**. Eine inoffizielle Mod für Satisfactory.

