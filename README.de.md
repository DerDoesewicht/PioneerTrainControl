# Pioneer Train Control 1.6.3

[English](README.md) · [Mod-Seite](https://ficsit.app/mod/PioneerTrainControl) · [Versionshinweise](docs/RELEASE-1.6.3-DE-EN.md) · [Problem melden](https://github.com/DerDoesewicht/PioneerTrainControl/issues)

Der erste Waggon liefert Computer ab und nimmt Quarzsand mit. Im zweiten bleibt das Wasser für den nächsten Bahnhof. Mit Pioneer Train Control legst du für jeden Waggon an jedem Fahrplanhalt die Fracht, den Zielbestand und die Abfahrtsbedingungen fest.

![Lok, Frachtwaggon und Tankwaggon an drei verbundenen 16-m-Modulen von PTC](docs/images/1.6.3/platforms.png)

**Neu in 1.6.3** · Der Greifer senkt einen Container oder Tank aus dem Schacht auf den leeren Waggon. Beim vollständigen Entladen hebt er ihn wieder an. Bei einem Teiltransfer bleibt der Behälter auf dem Waggon und die Rohrkupplung fährt zum Tankdeckel.

## Den ersten Halt einrichten

1. Installiere Pioneer Train Control mit dem Satisfactory Mod Manager. Schalte **Pioneer Train Control** auf HUB-Stufe 6 frei. Hast du den Meilenstein schon gekauft, erhältst du die neuen Rezepte beim Laden des Spielstands.
2. Baue einen Bahnhof und dahinter eine passende Plattform pro weiterem Fahrzeug. Schliesse Förderbänder oder Rohre an. Öffne auf der jeweiligen PTC-Plattform unter **Regeln** die gewünschten Ausgänge. Neue Ausgänge sind geschlossen.
3. Erstelle den Fahrplan. Öffne **Train Control** am Bahnhof oder gib im Chat `/ptc` ein. Wähle Zug und Halt.
4. Richte die Waggons ein, aktiviere die Haltregel und speichere. Die Änderungen gelten beim nächsten Andocken. Prüfe offene Ziele in der **Transportübersicht**.

| Waggon | Regel an diesem Halt | Ergebnis |
| --- | --- | --- |
| 1 · Fracht | Computer auf 0 entladen **UND** Quarzsand auf 1’000 beladen | Der Waggon gibt alle Computer ab und lädt dann Quarzsand bis zum Zielbestand von 1’000 Stück. |
| 2 · Wasser | **Nichts machen** | Das Wasser bleibt im Waggon. Der Zug wartet nicht auf diesen Waggon. |

**Ignorieren** überspringt das normale Abfahrtsziel. **Nichts machen** überspringt für diesen Waggon am gewählten Halt zusätzlich das Be- und Entladen sowie die Itemziele. Andere Waggons, Mindesthaltezeit, Zeitlimits und Partnerzüge zählen weiterhin.

## Einen kompakten Bahnhof bauen

Suche nach **PTC 16 m**. Jedes Modul belegt zwei mal zwei Fundamente. Zwei Bahnhöfe passen mit 16 m Abstand zwischen den Gleismitten nebeneinander.

| Module | Varianten |
| --- | --- |
| 2 Bahnhöfe | Kabine und Stromanschluss in Fahrtrichtung links oder rechts |
| 2 Frachtplattformen | Bandanschlüsse seitlich oder unten |
| 2 Flüssigkeitsplattformen | Rohranschlüsse seitlich oder unten |
| 1 Leerplattform | Platz für eine weitere Lok oder einen Waggon ohne Umschlag |

![Der Name Train Station 62 am Torbogen des kompakten Bahnhofs](docs/images/1.6.3/train-station.png)

Beide Stirnseiten zeigen den Namen aus dem Fahrplan. Lange Namen passen sich der Tafel an. Drehe eine seitliche Plattform um 180°, um die Anschlüsse auf die andere Seite zu legen. Prüfe danach die Positionen der Ein- und Ausgänge.

![Seitliche Anschlüsse an der türkisen Flüssigkeitsplattform und der orangefarbenen Frachtplattform](docs/images/1.6.3/connections.png)

**Untere Anschlüsse** liegen unter dem Gleis und zeigen zur Seite. Beim Bauen auf flachen Fundamenten mit 1, 2 oder 4 m Dicke passt sich der Anschlusskasten an. Lass darunter 4 m für den Kasten und zusätzlich Platz für Förderlifte oder Rohre frei. Wenn du die Fundamentdicke später änderst, setze die Plattform neu.

## Flüssigkeiten und Gase transportieren

Jede PTC-Flüssigkeitsplattform hat zwei getrennte Tanks mit standardmässig **je 3’200 m³**. Links fliesst die Zulieferung zum Zug. Rechts nimmt der Tank die Lieferung vom Waggon auf und versorgt die Ausgangsrohre. Jeder Tank fasst eine Flüssigkeit oder ein Gas. Beide Tanks können unterschiedliche Produkte enthalten.

![Zwei Tanks mit je 3’200 m³. Links fliessen pro Eingang 1’200 m³ Wasser pro Minute ein](docs/images/1.6.3/fluid-tanks.png)

Im Bild liefern die beiden Eingänge **je 1’200 m³/min**, zusammen **2’400 m³/min**. Links sind 2’301,225 m³ Wasser im Tank, rechts ist der Tank leer. **Fluss** zeigt die gemessene Menge pro Minute. Daneben stehen die Grenzen des angeschlossenen Rohrs und des PTC-Anschlusses. Die tatsächliche Menge hängt von Zufuhr, Rohrnetz und freiem Platz ab.

- Wähle für einen leeren Waggon **Flüssigkeit oder Gas wählen** und stelle **Voll** oder **Leer** mit einem Prozentwert ein. In der Waggonansicht siehst du den Inhalt in m³.
- Für einen Produktwechsel am selben Halt wählst du **Entladen → Beladen** und zwei unterschiedliche Produkte. Der Waggon muss zuerst vollständig leer sein. Leere beim Produktwechsel eines Tanks auch das angeschlossene Rohrnetz.
- Öffne unter **Regeln** die gewünschten Ausgänge. Bleibt ein Ausgangsrohr leer, prüfe zuerst den rechten Tank und den Ausgangsfilter.

## Fracht aus beiden Inventaren nehmen

Die PTC-Frachtplattform bietet standardmässig **48 Plätze pro Richtung**. Eingangsbänder füllen das linke Lager. Ausgangsbänder greifen nur auf das rechte zu. Klicke auf einen Stapel oder wähle **Alles nehmen** auf der gewünschten Seite. Was nicht ins Spielerinventar passt, bleibt im Lager. Während eines Transfers kann der Zugriff kurz gesperrt sein.

![6’743 Quarzsand im Beladelager und 394 Computer im Entladelager](docs/images/cargo-output-filter.png)

In dieser früheren Ansicht warten 6’743 Quarzsand auf die Verladung und 394 Computer auf den Abtransport per Band. Unter **Regeln** findest du die beiden Ausgangsfilter. **Spielerinventar & Zugmodus** öffnet die Standardansicht zum Sortieren des aktiven Lagers.

**Frühere Gameplay-Demo · 54 Sekunden · ohne Ton**

https://github.com/user-attachments/assets/ef5a06bd-db2f-4484-967b-cfedde6104e0

## Ein Waggon. Zwei Aufgaben. Ein Halt.

Entlade Motoren und lade am selben Halt Quarzsand in denselben Waggon. Ergänze für jede Ware eine Itemzeile, wähle **Beladen** oder **Entladen**, setze die Zielmenge und verwende **UND** für den vollständigen Austausch.

| Halt | Item | Aktion | Zielbestand im Waggon |
| --- | --- | --- | --- |
| Motor | Quarzsand | Entladen | 0 Rest |
| Motor | Motor | Beladen | 150 |
| Quarzsand | Motor | Entladen | 0 Rest |
| Quarzsand | Quarzsand | Beladen | 200 |

In diesem Beispiel gilt an beiden Halten UND. Jeder Halt hat eigene Regeln. Ein anderer Zug kann dieselbe Station mit anderen Regeln nutzen. Im selben Waggon wird zuerst der Entladezyklus beendet und danach beladen. Vorrat, Platz und passende Anschlüsse müssen vorhanden sein.

![Itemziele für Beladen und Entladen mit UND in Pioneer Train Control 1.1.0](docs/images/item-rules.png)

## Itemregeln steuern den Transfer

Pro Feststoffwaggon und Halt sind bis zu **16 unterschiedliche Itemzeilen** möglich.

- **Beladen** füllt den Waggon mit dem gewählten Item bis zum Zielbestand.
- **Entladen** gibt das Item bis zum eingestellten Restbestand ab. Mit **0** wird es vollständig entladen.
- **UND** verlangt alle Itemziele dieses Waggons.
- Bei **ODER** genügt eines der Itemziele dieses Waggons.

Die Zielmenge gibt den gewünschten Endbestand im Waggon an. Bei Ziel 150 und bereits 40 Stück werden noch 110 geladen. Bei Restziel 20 und 150 Stück werden 130 entladen.

Neue Itemzeilen begrenzen die tatsächlich übertragene Menge. Die bisherigen Regeln **Voll / Leer / Menge / Ignorieren** bleiben verfügbar. Deren Prozent- und bisherige Mengenziele bestimmen die Abfahrt. Ein nativer Transferzyklus kann einen Teilzielwert überschreiten.

UND/ODER gilt innerhalb eines Waggons. Weitere Waggonziele, Mindestwartezeit und Partnerbedingungen bleiben zusätzlich gültig. ODER kann die Abfahrt vor dem Beladen erlauben, wenn ein Entladeziel bereits erfüllt ist. Für einen vollständigen Austausch UND verwenden.

Itemzeilen gelten für **Feststoffe**. Für Flüssigkeiten und Gase wählst du das Produkt und ein Prozentziel.

## Schutz vor falscher Fracht

PTC prüft beim tatsächlichen Transfer die Zuordnung von Waggon und Plattform sowie die Fracht. Es wählt konfigurierte Items aus und berücksichtigt native Filter. Ungültige Ware oder eine unklare Zuordnung sperrt den Transfer. Der Grund erscheint in der Oberfläche. Mehrere relevante Items in einer Plattform bedeuten nicht, dass alle geladen werden.

Wenn Ware oder Platz fehlt, wartet der Zug. PTC erzeugt keine Waren und umgeht keine Inventarkapazität.

## Direkt am Bahnhof öffnen

Der Tab **Train Control** neben **Bahnhof** und **Fahrplan** öffnet die passende Stationsansicht. Alternativ funktioniert **`/ptc`** oder **`/traincontrol`** im Spielchat.

Zug und Fahrplanhalt auswählen, Waggonregeln bearbeiten, aktivieren und **Änderungen speichern**. Änderungen an einem laufenden Besuch gelten beim nächsten Andocken. Mit **Esc** schliessen.

Die Oberfläche folgt der Spielsprache **Deutsch oder Englisch**.

![Train-Control-Tab im Bahnhofsfenster](docs/images/station-tab.png)

## Gemischte Fracht nach Ziel verteilen

Der **Train Control Splitter** hat unabhängige Einstellungen für Links, Mitte und Rechts. Weise jedem Ausgang einen Bahnhof mit Plattform zu und wähle über die durchsuchbare Checkboxliste bis zu **64 Items pro Ausgang** aus.

| Ausgang | Modus | Ziel | Ausgewählte Items |
| --- | --- | --- | --- |
| Links | Automatisch | Plattform 1 | Motor und Quarzsand |
| Mitte | Automatisch | Plattform 2 | Kohle und Schwefel |
| Rechts | Nicht zugeordnet | Lager über das angeschlossene Band | Alle keinem anderen Ausgang zugeordneten Items |

Im Modus **Automatisch** wird jedes ausgewählte Item einzeln gegen den Ladebedarf des PTC-Zugs an der zugeordneten Plattform geprüft. Das Band muss tatsächlich zu dieser Plattform führen. Die Auswahl stellt keine Verbindung her.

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

Bahnhofsmodule, Plattformen und Splitter findest du im Baumenü in der PTC-Kategorie.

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

Wähle einen Partnerzug und dessen Halt. PTC setzt die Verbindung automatisch gegenseitig. Beide Halte müssen an unterschiedlichen Stationen liegen, damit beide Züge gleichzeitig andocken können. Beide Regeln vor dem Koppeln aktivieren und speichern. Die Partnerwahl speichert beide Richtungen sofort.

Sind bei beiden Zügen die Bedingungen und Mindestwartezeiten erfüllt, gibt PTC beide frei. Signale und freie Fahrwege bestimmen weiterhin, wann die Züge tatsächlich losfahren.

Gekoppelte Halte verwenden einen **Notfall-Timeout** anstelle des normalen Waggon-Timeouts. **0** bedeutet unbegrenzt warten. Ein Notfall-Timeout oder eine manuelle Freigabe gibt den betroffenen Zug frei, ohne seine Frachtziele als erfüllt zu markieren.

![Gegenseitige Partnerwahl und Notfall-Timeout](docs/images/synchronized-departure.png)

## Wartegründe erkennen

Die **Transportübersicht** zeigt Station oder Ziel, Füllstand, Wartezeit, aktuellen Wartegrund und letzten Freigabegrund. Suche nach Zugnamen, filtere die Liste oder wähle einen Zug zum Bearbeiten. Aktualisierung etwa alle fünf Sekunden.

Ein fertiger Zug kann auf seinen Partner warten. Zeigt der Waggon 195/200 Quarzsand und ist das Beladelager leer, fehlen noch fünf Stück.

![Transportübersicht mit Partnerwartezeit und offenen Itemzielen](docs/images/transport-overview.png)

## Regeln wiederverwenden

Mit **Kopieren und Vorlagen** kopierst du Haltregeln oder speicherst eine benannte Vorlage in der Welt. Die Zuordnung erfolgt nach der Position des Frachtwaggons. Die Waggonanzahl muss übereinstimmen. Eingefügte Regeln bleiben bis zum Speichern ein Entwurf. Items und Zielmengen vor dem Speichern prüfen.

## Kompatibilität und Rückmeldungen

PTC 1.6.3 ist für **Satisfactory ab CL 520140** mit SML `^3.12.1` ausgelegt. Installiere auf Server und Clients dieselbe PTC-Version. Getrennte Inventare und Tanks gehören zu den PTC-Plattformen. Die Standardplattformen behalten ihre ursprünglichen Lager.

Sichere vor dem Update den Spielstand. Beim Wechsel von einem einzelnen PTC-Lager bestimmt der bisherige Plattformmodus, welche Seite den Bestand übernimmt. Stoppe vor dem Abbau die Zufuhr. PTC berücksichtigt beide Feststofflager bei der Rückgabe. Entleere vorher die Tanks, wenn du ihren Inhalt behalten möchtest.

[Vollständiger Changelog](CHANGELOG-DE-EN.md)

Bitte bei Fehlern PTC-Version, Spielversion, Log, Regeln, Filter sowie Waggon-/Plattformbestände vor und nach dem Transfer angeben. Einzelspieler oder Multiplayer dazuschreiben. [Problem melden](https://github.com/DerDoesewicht/PioneerTrainControl/issues).

## Netzwerkverwendung

Pioneer Train Control kontaktiert keine externen Webdienste und sammelt keine Telemetrie. Im Multiplayer wird die bestehende Spielverbindung für Zug-/Stationsdaten, Frachtstatus, Inventarbestände, Regeln, Partner, Suchanfragen und Vorlagen verwendet. Regeln und Vorlagen werden im Spielstand des Hosts/Servers gespeichert. Diese Aussage betrifft die Mod selbst, nicht das Spiel oder andere Mods.

## KI-Verwendung

ChatGPT/Codex wurde umfangreich für C++-Code, Oberfläche, Skripte, Tests, Fehlersuche, Übersetzungen, Dokumentation und Releasetexte verwendet. Das bestehende Logo wurde mit einem KI-Bildwerkzeug erstellt. Gameplay-Screenshots und Demo-Video sind echte Spielaufnahmen. Die Mod führt im Spiel keine KI aus, ruft keinen KI-Dienst auf und sendet keine Spieldaten an einen KI-Anbieter.

Von **Doesewicht**. Eine inoffizielle Mod für Satisfactory.
