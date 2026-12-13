# Pioneer Train Control 1.4.0

**Deine Züge. Deine Regeln.**

Lege für jeden Zug, Halt und Waggon fest, welche Ware geladen oder entladen wird. Bestimme eigene Zielmengen je Item und koordiniere die Abfahrt mit einem Partnerzug.

[English](README.md) · [Mod-Seite](https://ficsit.app/mod/PioneerTrainControl) · [Neu in 1.4.0](docs/RELEASE-1.4.0-DE-EN.md) · [Problem melden](https://github.com/DerDoesewicht/PioneerTrainControl/issues)

## Zwei Inventare auf einer Frachtplattform

Ein Zug liefert Computer ab und nimmt am selben Halt Silica mit. Die **PTC-Frachtplattform** hält die Lieferung und die nächste Ladung getrennt. Jede Richtung hat die volle Plattformkapazität, auch wenn auf beiden Seiten dasselbe Item liegt.

Beim Öffnen der Plattform siehst du **beide Inventare nebeneinander**. Die Raster zeigen die tatsächlichen Plätze mit Item-Symbolen und Stapelgrössen. Zeige auf einen Stapel, um Namen und Menge zu sehen.

- **Regeln** öffnet die Filter für die beiden Ausgangsbänder. Mit **Zurück zum Inventar** oder **Esc** kehrst du zurück, ohne deinen Entwurf zu verlieren. Speichere Änderungen vor dem Schliessen der Plattform.
- **Spielerinventar & Zugmodus** öffnet die Standardansicht zum Verschieben oder Sortieren. Dort siehst du das aktive Plattforminventar neben deinem Spielerinventar.

| Inventar | Warenfluss | Bestand im Screenshot |
| --- | --- | --- |
| Beladen | Eingangsbänder → Waggon | 6’743 Silica · 34/48 Plätze |
| Entladen | Waggon → gefilterte Ausgangsbänder | 394 Computer · 8/48 Plätze |

![PTC-Frachtplattform mit 6’743 Silica zum Beladen links und 394 entladenen Computern rechts](docs/images/cargo-output-filter.png)

Die Zahlen über den Rastern zeigen die belegten Plätze. Links warten 33 volle Stapel Silica und ein Stapel mit 143 Stück. Rechts können die Ausgangsbänder die 394 Computer abtransportieren. Sie greifen dabei nur auf das Entladeinventar zu.

**Bestehender Spielstand?** Lege vor dem Update eine Sicherung an. Der bisherige Plattformmodus legt fest, welches Inventar den gesamten Bestand übernimmt. Das zweite startet leer. Sortiere gemischte Bestände vorher. Stoppe vor dem Abbau die Zufuhr und leere beide Inventare.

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

![Itemziele für Beladen und Entladen mit UND in Pioneer Train Control 1.1.0](docs/images/item-rules.png)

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

**Nicht zugeordnet** lässt nur Ware passieren, die an keinem anderen Ausgang ausdrücklich ausgewählt ist. Zugeordnete Ware bleibt auch bei einem geschlossenen Ausgang, ohne Zug oder nach Erreichen des Ziels reserviert. Dies ist keine Überlaufregel für zugeordnete Items. Eine Plattform- oder eigene Itemauswahl ist für diesen Modus nicht nötig.

Passende Ware wird im gemeinsamen Splitterinventar gesucht. Ein unpassendes Item im festen Ausgangsplatz verdeckt dadurch nicht länger passende Ware in anderen Plätzen. Items werden nicht gelöscht. Volle Ziele oder ein vollständig mit nicht weiterleitbarer Ware gefülltes Inventar können weiterhin Rückstau verursachen.

![Mehrere Items für einen Splitterausgang auswählen](docs/images/splitter-item-selection.png)

![Bahnhof und nummerierte Frachtplattform auswählen](docs/images/splitter-platform-selection.png)

<details>
<summary>Ausgangsmodus auswählen</summary>

![Modusauswahl im bereitgestellten Spieltest](docs/images/splitter-modes.png)

Die Aufnahmen zeigen die Modusauswahl vor der Einführung von **Nicht zugeordnet**.

</details>

## Bandausgänge der Frachtplattform filtern

Beide Ausgänge greifen ausschliesslich auf das **Entladeinventar** zu. Für jeden Ausgang kannst du einen eigenen Filter setzen.

- **Alle Items** gibt alle im Entladeinventar verfügbaren Waren frei.
- **Ausgewählte Items** lässt bis zu 64 ausgewählte Itemtypen pro Ausgang durch.
- **Gesperrt** hält das Band an. Neue Ausgänge starten in diesem Modus.

Gesperrte Ware bleibt im Entladeinventar. Ist es voll, öffne einen passenden Filter und prüfe, ob das Band Platz hat. **Spielerinventar & Zugmodus** öffnet die Standardansicht für den aktuellen Zugmodus. Die Itemregeln des Zugs bestimmen, was der Waggon lädt oder entlädt.

Die Plattform und der Splitter gehören zum Tier-6-Meilenstein **Pioneer Train Control**. Bereits freigeschaltete Meilensteine erhalten das Rezept beim Laden des Spielstands. Im Baumenü findest du beide Gebäude in der PTC-Kategorie.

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

## Kompatibilität und Rückmeldungen

PTC 1.4.0 benötigt **SML ^3.12.1**. Verwende auf dem Server und allen Clients dieselbe PTC-Version. Das Doppelinventar gilt nur für die PTC-Frachtplattform für Feststoffe. Normale Frachtplattformen und Flüssigplattformen behalten ihr bisheriges Verhalten.

[Vollständiger Changelog](CHANGELOG-DE-EN.md)

Bitte bei Fehlern PTC-Version, Spielversion, Log, Regeln, Filter sowie Waggon-/Plattformbestände vor und nach dem Transfer angeben. Einzelspieler oder Multiplayer dazuschreiben. [Problem melden](https://github.com/DerDoesewicht/PioneerTrainControl/issues).

## Netzwerkverwendung

Pioneer Train Control kontaktiert keine externen Webdienste und sammelt keine Telemetrie. Im Multiplayer wird die bestehende Spielverbindung für Zug-/Stationsdaten, Frachtstatus, Inventarbestände, Regeln, Partner, Suchanfragen und Vorlagen verwendet. Regeln und Vorlagen werden im Spielstand des Hosts/Servers gespeichert. Diese Aussage betrifft die Mod selbst, nicht das Spiel oder andere Mods.

## KI-Verwendung

ChatGPT/Codex wurde umfangreich für C++-Code, Oberfläche, Skripte, Tests, Fehlersuche, Übersetzungen, Dokumentation und Releasetexte verwendet. Das bestehende Logo wurde mit einem KI-Bildwerkzeug erstellt. Gameplay-Screenshots und Demo-Video sind echte Spielaufnahmen. Die Mod führt im Spiel keine KI aus, ruft keinen KI-Dienst auf und sendet keine Spieldaten an einen KI-Anbieter.

Von **Doesewicht**. Eine inoffizielle Mod für Satisfactory.

