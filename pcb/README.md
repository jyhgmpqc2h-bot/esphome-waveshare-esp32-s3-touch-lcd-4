# Battery and mains measuring board (optional)

**[English](#english) · [Deutsch](#deutsch)**

![Board, top side](board-top.png)

## English

**You do not need this board.** The panel also runs on the UPS without it. Then it cannot see the cells: no battery level, no low-battery warning and no deep sleep protection from the firmware. If you want to know how full the battery is and want safer battery operation, order this board.

It carries an ADS1115 and measures two things: the cell voltage and whether the power supply is plugged in. The firmware for it is `display-panel/ups.yaml`.

- 34 × 19 mm, 2 layers, 1.6 mm, two M2 holes that match the housing
- Labels on the board are German: **AKKU** = battery, **NETZ** = mains / USB input
- Status: the circuit was tested on a breadboard, KiCad's design rule check reports 0 errors, and the boards were manufactured by JLCPCB. The finished board has passed my endurance test and runs reliably in my own panel.

### Files

| File | For |
|---|---|
| `gerber.zip` | the bare board |
| `bom-jlcpcb.csv` | parts list for assembly |
| `cpl-jlcpcb.csv` | placement for assembly |
| `battery-monitor.kicad_pcb` | KiCad 10 board file, if you want to change it (there is no schematic) |

### Parts

| Part | Value | LCSC |
|---|---|---|
| U1 | ADS1115IDGSR | C37593 |
| R2, R4 | 100 kΩ 1 %, 0603 | C25803 |
| C1, C3, C4 | 100 nF, 0603 | C14663 |
| C2 | 1 µF, 0603 | C15849 |
| J1, J2 | pin headers 2.54 mm, 4 and 2 pins | solder these yourself |
| **R1, R3** | **100 kΩ 1 %, wired, plus heat-shrink** | **not on the board**, they go directly onto the UPS board |

### Ordering at [JLCPCB](https://jlcpcb.com/)

1. Upload `gerber.zip`. 2 layers, 1.6 mm, FR4 TG135, 5 pieces, lead-free HASL, colour as you like.
2. Switch on **PCB Assembly**: Economic, top side.
3. Upload `bom-jlcpcb.csv` as BOM and `cpl-jlcpcb.csv` as CPL. All 4 lines must be matched.
4. **Check the preview:** the dot on the chip (pin 1) must be at the **top left**, next to the small triangle. If not, rotate the chip there.
5. Five assembled boards cost me about 24 € plus shipping (November 2026).

### Wiring

Solder only **without cells and without the power supply**.

| From | Through | To |
|---|---|---|
| Battery + on the UPS board | R1 100 kΩ, directly at the UPS board | J2 AKKU |
| 5V+ next to the USB-C input of the UPS board | R3 100 kΩ, directly at the UPS board | J2 NETZ |
| J1 SCL, SDA, GND, VCC | – | same names on the green terminal of the display board, jumper H3 on **3V3** |

- R1 and R3 must sit at the UPS board, insulated with heat-shrink. Otherwise the thin wire carries the full battery voltage, and a short becomes dangerous.
- There is no separate GND wire from the UPS board. Ground comes through the USB-C cable and the display, so the values are only right when the display is connected.
- Find battery + on your own UPS board with a multimeter. Boards differ.

### Before first power-on

Cells out, power supply off, multimeter on beep:

1. VCC to GND: no continuous beep.
2. SDA to SCL, SDA to GND, SCL to GND: no continuous beep.
3. Never lay the board on or under the UPS board. Insulate loose wire ends one by one.

Then follow the steps under "Inserting the cells". At the end compare the battery voltage in Home Assistant with your multimeter and adjust `battery_factor` in `ups.yaml`.

### Inserting the cells

> **Danger:** a cell inserted the wrong way round short-circuits the board. The holders can melt within seconds, and there is a risk of fire.

1. Use two new, identical cells. Measure each one: 3.0 to 4.2 V, at most 0.05 V apart. Mark the plus end with tape. Flat-top cells look almost the same on both ends.
2. Insert the **first** cell as printed on the board. Wait ten seconds, nothing may get warm.
3. Measure the **empty** slot, red probe at the plus contact. It must show the voltage of the first cell **without a minus sign**. Minus or 0 V: take the cell out and stop.
4. Only then insert the second cell the same way round.
5. Measure the UPS output before you connect the display: 4.8 to 5.3 V.

This applies to UPS boards that connect both cells in parallel, like the one used here.

### License and liability

The board files are under the MIT license of this repository. They were created with the help of AI and come without any warranty. I accept no liability for damage of any kind. Build and use at your own risk.

---

## Deutsch

**Du brauchst diese Platine nicht unbedingt.** Das Panel läuft auch ohne sie an der UPS. Dann kennt es den Akku aber nicht: kein Akkustand, keine Warnung und kein Tiefentladeschutz durch die Firmware. Wenn du wissen willst, wie voll der Akku ist, und beim Akkubetrieb sicherer gehen willst, bestell dir diese Platine.

Auf ihr sitzt ein ADS1115. Sie misst die Akkuspannung und ob das Netzteil steckt. Die passende Firmware ist `display-panel/ups.yaml`.

- 34 × 19 mm, 2 Lagen, 1,6 mm, zwei M2-Löcher passend zum Gehäuse
- Stand: Die Schaltung ist auf dem Steckbrett getestet, die Regelprüfung von KiCad meldet 0 Fehler, und die Platinen wurden bei JLCPCB gefertigt. Die fertige Platine hat meinen Dauertest bestanden und läuft zuverlässig in meinem eigenen Panel.

Dateien und Bauteile stehen in den Tabellen oben. **R1 und R3 (je 100 kΩ, bedrahtet) sitzen nicht auf der Platine**, sondern direkt an der UPS-Platine.

### Bestellen bei [JLCPCB](https://jlcpcb.com/)

1. `gerber.zip` hochladen. 2 Lagen, 1,6 mm, FR4 TG135, 5 Stück, bleifreies HASL, Farbe nach Wunsch.
2. **PCB Assembly** einschalten: Economic, Top Side.
3. `bom-jlcpcb.csv` als BOM und `cpl-jlcpcb.csv` als CPL hochladen. Alle 4 Zeilen müssen zugeordnet sein.
4. **Vorschau prüfen:** Der Punkt auf dem Chip (Pin 1) muss **oben links** am kleinen Dreieck liegen. Sonst dort drehen.
5. Fünf bestückte Platinen haben mich etwa 24 € plus Versand gekostet (November 2026).

### Verkabeln

Nur **ohne Akkus und ohne Netzteil** löten.

| Von | Über | Nach |
|---|---|---|
| Akku-Plus an der UPS-Platine | R1 100 kΩ, direkt an der UPS-Platine | J2 AKKU |
| 5V+ neben dem USB-C-Eingang der UPS-Platine | R3 100 kΩ, direkt an der UPS-Platine | J2 NETZ |
| J1 SCL, SDA, GND, VCC | – | gleiche Namen an der grünen Klemme des Displays, Jumper H3 auf **3V3** |

- R1 und R3 müssen an der UPS-Platine sitzen, isoliert mit Schrumpfschlauch. Sonst führt das dünne Kabel die volle Akkuspannung, und ein Kurzschluss wird gefährlich.
- Ein eigenes GND-Kabel von der UPS-Platine gibt es nicht. GND kommt über das USB-C-Kabel und das Display. Die Werte stimmen deshalb nur mit angeschlossenem Display.
- Such Akku-Plus auf deiner UPS-Platine mit dem Multimeter. Die Platinen unterscheiden sich.

### Vor dem ersten Einschalten

Akkus draußen, Netzteil ab, Multimeter auf Piepser:

1. VCC gegen GND: kein Dauerton.
2. SDA gegen SCL, SDA gegen GND, SCL gegen GND: kein Dauerton.
3. Die Platine nie auf oder unter die UPS-Platine legen. Lose Kabelenden einzeln abkleben.

Danach die Akkus wie unten beschrieben einlegen. Zum Schluss die Akkuspannung in Home Assistant mit dem Multimeter vergleichen und `battery_factor` in `ups.yaml` anpassen.

### Akkus einlegen

> **Gefahr:** Ein verkehrt herum eingelegter Akku schließt die Platine kurz. Die Halter können in Sekunden schmelzen, und es besteht Brandgefahr.

1. Zwei neue, gleiche Akkus nehmen. Jeden messen: 3,0 bis 4,2 V, höchstens 0,05 V Unterschied. Das Plus-Ende mit Klebeband markieren. Flat-Top-Akkus sehen an beiden Enden fast gleich aus.
2. Den **ersten** Akku wie aufgedruckt einlegen. Zehn Sekunden warten, nichts darf warm werden.
3. Den **leeren** Schacht messen, rote Spitze am Plus-Kontakt. Richtig ist die Spannung des ersten Akkus **ohne Minuszeichen**. Bei Minus oder 0 V: Akku raus und aufhören.
4. Erst dann den zweiten Akku genauso herum einlegen.
5. Den UPS-Ausgang messen, bevor das Display drankommt: 4,8 bis 5,3 V.

Das gilt für UPS-Platinen, die beide Akkus parallel schalten, so wie die hier verwendete.

### Lizenz und Haftung

Die Platinendateien stehen unter der MIT-Lizenz dieses Repositorys. Sie sind mit Hilfe von KI entstanden und kommen ohne jede Gewährleistung. Ich übernehme keine Haftung für Schäden jeglicher Art. Nachbau und Nutzung auf eigene Gefahr.
