# Pioneer Train Control 1.6.3

## English

Deliver computers, pick up silica and keep the water for the next station. **Pioneer Train Control** lets you decide what each wagon does at every stop and when the train can leave.

![A locomotive, a freight car and a tank car at three adjoining 16 m PTC modules](https://raw.githubusercontent.com/DerDoesewicht/PioneerTrainControl/b308a2e691842304b2ce079c3d75aa1389223374/docs/images/1.6.3/platforms.png)

## Compact stations and animated platforms

Build two stations side by side with **16 m between track centres**. Each module fits on two by two foundations. Search the build menu for **PTC 16 m**.

- Choose a station with the cabin on the left or right in the direction of travel. The timetable name appears at both ends.
- Place a freight or fluid platform with side or bottom connections. Rotate the side version 180° to move the ports to the opposite side. Bottom connections adjust to flat 1, 2 and 4 m foundations when placed.
- Use the empty platform for a second locomotive or a wagon that needs no transfer.

![Train Station 62 above the track on the front of the compact station](https://raw.githubusercontent.com/DerDoesewicht/PioneerTrainControl/b308a2e691842304b2ce079c3d75aa1389223374/docs/images/1.6.3/train-station.png)

**New in 1.6.3** · The hoist lowers a container or tank from the overhead bay onto an empty wagon and lifts it back after a full unload. During a partial transfer the body stays on the wagon. The fluid coupling moves to the tank hatch.

## Set a rule for each wagon

Unlock **Pioneer Train Control** in HUB Tier 6. Create a timetable, then open **Train Control** at the station or enter `/ptc` in chat. Select a train and stop.

1. On wagon 1, set **Computer** to **Unload** with a target of **0**. Add **Silica** with **Load** and a target of **1,000**. Choose **AND** to require both goals.
2. For wagon 2, choose **Do nothing** to leave its water aboard. This skips both transfers and waiting for that wagon at this stop.
3. Enable the rule and save. On the next visit, wagon 1 delivers the computers and tops up its silica. With 200 already aboard it picks up 800 more.

You can set up to **16 item targets** per solid freight wagon per stop. Use **OR** when any one target is enough. For a liquid or gas, select the product and a fill percentage.

## Separate loading and unloading storage

![Side connections on the turquoise fluid platform and the orange freight platform](https://raw.githubusercontent.com/DerDoesewicht/PioneerTrainControl/b308a2e691842304b2ce079c3d75aa1389223374/docs/images/1.6.3/connections.png)

**Freight** · Each direction has 48 slots at standard capacity. Input belts fill the left inventory. Output belts draw only from the right. Click a stack to take it or choose **Take all** on either side.

**Fluids** · The loading and unloading tanks each hold 3,200 m³ at standard capacity. Each accepts one liquid or gas at a time. The two tanks can hold different products.

**Open your outputs under Rules.** New belt and pipe outputs start closed. Allow all products or choose an individual filter for each output.

![Two 3,200 m³ tanks with water flowing into the left tank at 1,200 m³/min through each inlet](https://raw.githubusercontent.com/DerDoesewicht/PioneerTrainControl/b308a2e691842304b2ce079c3d75aa1389223374/docs/images/1.6.3/fluid-tanks.png)

The two inlets in this setup deliver **1,200 m³/min each**, giving **2,400 m³/min** in total. The tank view shows actual flow, the pipe limit and the PTC limit separately. Your supply and pipe network determine the rate you get.

## Manage a rail network

- Route mixed belts with the **Train Control Splitter**. Assign outputs to stations and platforms or send unassigned items to storage.
- Link partner trains for a coordinated departure. Check the transport overview to see which wagon or partner is keeping a train at the station.
- Save templates and reuse rules on other trains with matching wagon counts.

Back up your save before updating. Use **PTC 1.6.3** on the server and all clients. The interface supports English and German. Requires Satisfactory CL 520140 or later and SML `^3.12.1`.

[GitHub guide](https://github.com/DerDoesewicht/PioneerTrainControl) · [Changelog](https://github.com/DerDoesewicht/PioneerTrainControl/blob/main/CHANGELOG-DE-EN.md) · [Report a problem](https://github.com/DerDoesewicht/PioneerTrainControl/issues)

---

## Deutsch

Computer abliefern, Quarzsand mitnehmen und das Wasser für den nächsten Bahnhof im Zug lassen. Mit **Pioneer Train Control** bestimmst du für jeden Waggon an jedem Halt, was er lädt oder entlädt und wann der Zug abfahren darf.

## Kompakte Bahnhöfe und animierte Plattformen

Baue zwei Bahnhöfe mit **16 m Abstand zwischen den Gleismitten** nebeneinander. Jedes Modul belegt zwei mal zwei Fundamente. Suche im Baumenü nach **PTC 16 m**.

- Wähle einen Bahnhof mit Kabine in Fahrtrichtung links oder rechts. Beide Stirnseiten zeigen den Namen aus dem Fahrplan.
- Baue Fracht- und Flüssigkeitsplattformen mit seitlichen oder unteren Anschlüssen. Drehe die seitliche Variante um 180°, um die Anschlüsse auf die andere Seite zu legen. Untere Anschlüsse passen sich beim Bau an flache Fundamente mit 1, 2 oder 4 m Dicke an.
- Nutze die Leerplattform für eine zweite Lok oder einen Waggon ohne Umschlag.

**Neu in 1.6.3** · Der Greifer senkt einen Container oder Tank aus dem Schacht auf den leeren Waggon. Beim vollständigen Entladen hebt er ihn wieder an. Bei einem Teiltransfer bleibt der Behälter auf dem Waggon und die Rohrkupplung fährt zum Tankdeckel.

## Jeden Waggon einzeln steuern

Schalte **Pioneer Train Control** auf HUB-Stufe 6 frei. Erstelle einen Fahrplan und öffne am Bahnhof **Train Control** oder gib im Chat `/ptc` ein. Wähle Zug und Halt.

1. Stelle beim ersten Waggon für **Computer** die Aktion **Entladen** mit Ziel **0** ein. Ergänze **Quarzsand** mit **Beladen** und Ziel **1’000**. Wähle **UND**, damit beide Ziele erfüllt sein müssen.
2. Wähle beim zweiten Waggon **Nichts machen**. Das Wasser bleibt im Waggon. An diesem Halt wird er weder be- noch entladen und hält den Zug nicht auf.
3. Aktiviere die Regel und speichere. Beim nächsten Besuch gibt der erste Waggon die Computer ab und füllt den Quarzsand auf. Sind noch 200 Stück an Bord, lädt er 800 dazu.

Pro Feststoffwaggon und Halt sind bis zu **16 Itemziele** möglich. Mit **ODER** genügt ein erfülltes Ziel. Für Flüssigkeiten und Gase wählst du das Produkt und ein Prozentziel.

## Getrennte Lager zum Beladen und Entladen

**Fracht** · Pro Richtung stehen standardmässig 48 Plätze zur Verfügung. Eingangsbänder füllen das linke Lager. Ausgangsbänder greifen nur auf das rechte zu. Klicke auf einen Stapel oder wähle **Alles nehmen** auf der gewünschten Seite.

**Flüssigkeiten** · Belade- und Entladetank fassen standardmässig je 3’200 m³. Jeder Tank nimmt eine Flüssigkeit oder ein Gas auf. Die beiden Tanks können unterschiedliche Produkte enthalten.

**Öffne die Ausgänge unter Regeln.** Neue Band- und Rohrausgänge sind geschlossen. Gib alle Produkte frei oder setze für jeden Ausgang einen eigenen Filter.

Im gezeigten Aufbau liefern zwei Eingänge **je 1’200 m³/min**, zusammen **2’400 m³/min**. Die Tankansicht zeigt den gemessenen Durchfluss, das Rohrlimit und das PTC-Limit getrennt an. Wie viel tatsächlich ankommt, hängt von Zufuhr und Rohrnetz ab.

## Das Streckennetz steuern

- Verteile gemischte Fracht mit dem **Train Control Splitter** auf Bahnhöfe und Plattformen. Leite nicht zugeordnete Items ins Lager.
- Kopple Partnerzüge für eine gemeinsame Abfahrt. In der Transportübersicht siehst du, auf welchen Waggon oder Partnerzug ein Zug wartet.
- Speichere Regeln als Vorlage und übernimm sie für andere Züge mit gleicher Waggonanzahl.

Sichere vor dem Update deinen Spielstand. Verwende auf Server und Clients **PTC 1.6.3**. Die Oberfläche unterstützt Deutsch und Englisch. Erforderlich sind Satisfactory ab CL 520140 und SML `^3.12.1`.

[Deutsche Anleitung](https://github.com/DerDoesewicht/PioneerTrainControl/blob/main/README.de.md) · [Changelog](https://github.com/DerDoesewicht/PioneerTrainControl/blob/main/CHANGELOG-DE-EN.md) · [Problem melden](https://github.com/DerDoesewicht/PioneerTrainControl/issues)
