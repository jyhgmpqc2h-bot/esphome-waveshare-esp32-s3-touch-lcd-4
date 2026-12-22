# ESPHome wall panel for the Waveshare ESP32-S3-Touch-LCD-4

**[English](#english) · [Deutsch](#deutsch)**

A small touch panel for Home Assistant: ESPHome firmware with an LVGL user
interface for the 4" 480 × 480 Waveshare board, with optional
battery backup (UPS). It belongs to the 3D-printed case on MakerWorld:
**MakerWorld link: _coming soon_**

<!-- optional: add a photo or screenshot here -->

---

## English

### What you get

- Display, touch, backlight, buzzer and power button of the board working in ESPHome
- Two example pages:
  - **Home**: clock, date, temperature and humidity from Home Assistant
  - **Lights**: two light tiles (tap = on/off, hold = brightness slider)
- Swipe left/right or use the bottom bar to switch pages
- Setup help on the screen: shows step by step what is still missing (Wi-Fi, Home Assistant, your entities)
- Screen switches off after 60 s without touch, brightness follows the time of day
- Optional (`ups.yaml`): battery level, "USB power connected", low-battery
  warning and deep sleep protection for the cells

This is a starting point for people who know ESPHome. You will want to
change the pages for your own home.

### Hardware

| Part | Notes |
|---|---|
| Waveshare **ESP32-S3-Touch-LCD-4**, hardware **rev. 4.0** | IO expander CH32V003, touch GT911. Only tested with rev. 4.0; other revisions may need changes. |
| USB-C power supply, 5 V / 3 A | |
| *Optional:* 5 V UPS board for 2 × 18650 cells | sits between the power supply and the panel |
| *Optional:* 2 × 18650 Li-ion cells (flat top) | |
| *Optional:* ADS1115 ADC module + 4 × 100 kΩ resistors | measures battery and USB input |

The full parts list for the case is on the MakerWorld page.

#### Optional battery measurement (`ups.yaml`)

The UPS board itself has no data connection, so an ADS1115 measures two voltages:

| ADS1115 | connected to |
|---|---|
| VDD | 3.3 V of the panel's I2C connector |
| GND | GND of the panel (and of the UPS board) |
| SDA / SCL | SDA (GPIO15) / SCL (GPIO7) of the panel's I2C connector |
| ADDR | GND → address 0x48 |
| A0 | battery + through a 100 kΩ / 100 kΩ divider (half the voltage) |
| A1 | USB input 5 V+ of the UPS board through a 100 kΩ / 100 kΩ divider |

Put the upper 100 kΩ resistor of each divider right at the UPS board, so the
measuring wire never carries the full voltage without a resistor.

Instead of a ready-made ADS1115 module you can order a small board that fits the
housing: files and instructions are in [`pcb/`](pcb/). It is optional. The panel also
runs without any measurement, but then it shows no battery level and the firmware
cannot protect the cells from deep discharge.

**Read "Inserting the cells" in [`pcb/README.md`](pcb/README.md) before you insert any cells.**
A reversed cell causes a short circuit and a risk of fire.

After the first start, compare **Battery voltage** in Home Assistant with a
multimeter and adjust `battery_factor` in `display-panel/ups.yaml` if needed. Then switch on
**Battery protection** in Home Assistant (it is off by default).

No UPS? Remove the line `ups: !include display-panel/ups.yaml` at the bottom of
`display-panel.yaml`. Everything else works without it.

### Files

| File | What it is |
|---|---|
| `display-panel.yaml` | main file: hardware, touch, display, **your entities** (at the top) |
| `display-panel/ui-example.yaml` | the screen layout (LVGL) |
| `display-panel/ups.yaml` | optional battery monitoring |
| `pcb/` | optional measuring board: order files and instructions |
| `secrets.yaml.example` | template for your Wi-Fi and keys |
| `fonts/mdi.ttf` | Material Design Icons (Apache 2.0) |

The two package files sit in the subfolder `display-panel/` on purpose: the
ESPHome add-on would otherwise list them as extra (broken) devices.

The text font (Inter, SIL OFL) is downloaded by ESPHome from Google Fonts while compiling.

### Flashing

1. Install ESPHome: either the **ESPHome Device Builder** add-on in Home
   Assistant, or the command line (`pip install esphome`).
2. Copy all files of this folder, **including the folders `fonts/` and `display-panel/`**, into your
   ESPHome config folder (with the add-on: `/config/esphome/`).
3. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your values.
   The add-on already has a `secrets.yaml`: add the keys there instead.
4. Enter your entities at the top of `display-panel.yaml` (see below).
5. First flash over USB:
   ```bash
   esphome run display-panel.yaml
   ```
   With the add-on: *Install → Plug into this computer*. If the board is not
   found, hold **BOOT**, press **RESET**, release **BOOT**, and try again.
6. Later updates work over Wi-Fi (OTA).

Tested with ESPHome **2026.12.1** on a rev. 4.0 board without the UPS part: display, touch, Wi-Fi setup and
the connection to Home Assistant. Not tested on the board yet: switching real lights with this example, and
`ups.yaml` (only checked with `esphome config` and `esphome compile`).

Picture flickers or leaves ghost images? See the VCOM note at `init_sequence:` in `display-panel.yaml`.

### Adding it to Home Assistant

1. Home Assistant usually finds the panel by itself
   (*Settings → Devices & services*). Otherwise add the **ESPHome**
   integration with the panel's IP address.
2. Enter the `api_encryption_key` from your `secrets.yaml`.
3. **Important:** open the ESPHome integration, click *Configure* on the
   panel and enable **"Allow the device to perform Home Assistant actions"**.
   Without it, the light tiles show the state but cannot switch anything.

### Using your own entities

At the top of `display-panel.yaml`:

```yaml
substitutions:
  light_1_entity: light.example_1      # <- your light
  light_1_name: "Ceiling light"        # <- text on the tile
  light_2_entity: light.example_2
  light_2_name: "Floor lamp"
  temperature_entity: sensor.example_temperature
  humidity_entity: sensor.example_humidity
```

You find the entity IDs in Home Assistant under
*Settings → Devices & services → Entities*.

More lights or other pages: edit `display-panel/ui-example.yaml`. Everything that has to
be extended for another light is marked with `LIGHT LIST`. The
[ESPHome LVGL docs](https://esphome.io/components/lvgl/) explain all widgets.

### AI and liability

The software was written with the help of AI. It is provided as is, without any warranty. I accept no liability for damage of any kind. Use it at your own risk.

### License

The YAML files of this project: MIT (see `LICENSE`).

Third-party parts:

| Part | License | In this repo? |
|---|---|---|
| Material Design Icons (`fonts/mdi.ttf`, Pictogrammers) | Apache 2.0, see `fonts/LICENSE-mdi.txt` | yes, unmodified |
| Inter font (Rasmus Andersson) | SIL Open Font License 1.1 | no, ESPHome downloads it from Google Fonts while compiling |
| ESPHome | MIT (Python) / GPLv3 (C++ runtime) | no |
| LVGL | MIT | no, part of ESPHome |

This repo contains no compiled firmware. If you share a compiled `.bin`,
the GPLv3 of the ESPHome runtime applies to it.

---

## Deutsch

### Was drin ist

- Display, Touch, Hintergrundlicht, Summer und Ein-Aus-Taste des Boards laufen mit ESPHome
- Zwei Beispielseiten:
  - **Home**: Uhr, Datum, Temperatur und Luftfeuchte aus Home Assistant
  - **Lights**: zwei Licht-Kacheln (tippen = an/aus, halten = Helligkeitsregler)
- Seiten wechseln: nach links/rechts wischen oder unten auf die Leiste tippen
- Einrichtungs-Hilfe auf dem Display (englisch): zeigt Schritt für Schritt, was noch fehlt (WLAN, Home Assistant, eigene Entities)
- Das Display geht nach 60 s ohne Berührung aus, die Helligkeit folgt der Uhrzeit
- Optional (`ups.yaml`): Akkustand, „Netzteil steckt“, Warnung bei fast leerem
  Akku und Tiefschlaf zum Schutz der Zellen

Das ist eine Vorlage für Leute, die ESPHome schon kennen. Die Seiten passt du
an dein eigenes Zuhause an. Die Texte auf dem Display sind englisch; du
kannst sie direkt in `display-panel/ui-example.yaml` übersetzen (Wochentage und Monate
stehen im Abschnitt `interval:`).

### Hardware

| Teil | Hinweis |
|---|---|
| Waveshare **ESP32-S3-Touch-LCD-4**, Hardware **Rev. 4.0** | IO-Expander CH32V003, Touch GT911. Nur mit Rev. 4.0 getestet; andere Revisionen brauchen eventuell Änderungen. |
| USB-C-Netzteil, 5 V / 3 A | |
| *Optional:* 5-V-UPS-Platine für 2 × 18650-Zellen | sitzt zwischen Netzteil und Panel |
| *Optional:* 2 × 18650-Li-Ionen-Zellen (Flat Top) | |
| *Optional:* ADS1115-Messmodul + 4 × 100-kΩ-Widerstände | misst Akku und Netzteil-Eingang |

Die vollständige Teileliste zum Gehäuse steht auf der MakerWorld-Seite.

#### Optionale Akkumessung (`ups.yaml`)

Die UPS-Platine hat keine Datenleitung. Deshalb misst ein ADS1115 zwei Spannungen:

| ADS1115 | verbunden mit |
|---|---|
| VDD | 3,3 V an der I2C-Klemme des Panels |
| GND | GND des Panels (und der UPS-Platine) |
| SDA / SCL | SDA (GPIO15) / SCL (GPIO7) an der I2C-Klemme des Panels |
| ADDR | GND → Adresse 0x48 |
| A0 | Akku + über einen Teiler 100 kΩ / 100 kΩ (halbe Spannung) |
| A1 | Netzteil-Eingang 5 V+ der UPS-Platine über einen Teiler 100 kΩ / 100 kΩ |

Setze den oberen 100-kΩ-Widerstand jedes Teilers direkt an die UPS-Platine.
So führt das Messkabel nie die volle Spannung ohne Widerstand.

Statt eines fertigen ADS1115-Moduls kannst du eine kleine Platine bestellen, die ins
Gehäuse passt: Dateien und Anleitung liegen in [`pcb/`](pcb/). Sie ist optional. Das
Panel läuft auch ganz ohne Messung, zeigt dann aber keinen Akkustand, und die
Firmware kann die Akkus nicht vor Tiefentladung schützen.

**Lies „Akkus einlegen“ in [`pcb/README.md`](pcb/README.md), bevor du Akkus einlegst.**
Ein verkehrt herum eingelegter Akku verursacht einen Kurzschluss und Brandgefahr.

Vergleiche nach dem ersten Start **Battery voltage** in Home Assistant mit
einem Multimeter und passe bei Bedarf `battery_factor` in `display-panel/ups.yaml` an.
Schalte danach in Home Assistant **Battery protection** ein (ab Werk aus).

Keine UPS? Lösche ganz unten in `display-panel.yaml` die Zeile
`ups: !include display-panel/ups.yaml`. Der Rest läuft auch ohne.

### Dateien

| Datei | Inhalt |
|---|---|
| `display-panel.yaml` | Hauptdatei: Hardware, Touch, Display, **deine Entities** (ganz oben) |
| `display-panel/ui-example.yaml` | die Oberfläche (LVGL) |
| `display-panel/ups.yaml` | optionale Akkumessung |
| `pcb/` | optionale Messplatine: Bestelldateien und Anleitung |
| `secrets.yaml.example` | Vorlage für WLAN und Schlüssel |
| `fonts/mdi.ttf` | Material Design Icons (Apache 2.0) |

Die beiden Paket-Dateien liegen absichtlich im Unterordner `display-panel/`:
sonst zeigt das ESPHome-Add-on sie als zusätzliche (kaputte) Geräte an.

Die Textschrift (Inter, SIL OFL) lädt ESPHome beim Kompilieren selbst von Google Fonts.

### Flashen

1. ESPHome installieren: entweder das Add-on **ESPHome Device Builder** in
   Home Assistant oder die Kommandozeile (`pip install esphome`).
2. Alle Dateien dieses Ordners **samt den Ordnern `fonts/` und `display-panel/`** in deinen
   ESPHome-Ordner kopieren (beim Add-on: `/config/esphome/`).
3. `secrets.yaml.example` nach `secrets.yaml` kopieren und ausfüllen.
   Das Add-on hat schon eine `secrets.yaml`: dann die Einträge dort ergänzen.
4. Oben in `display-panel.yaml` deine Entities eintragen (siehe unten).
5. Das erste Mal per USB flashen:
   ```bash
   esphome run display-panel.yaml
   ```
   Beim Add-on: *Install → Plug into this computer*. Wird das Board nicht
   gefunden: **BOOT** halten, **RESET** drücken, **BOOT** loslassen, nochmal versuchen.
6. Spätere Updates gehen per WLAN (OTA).

Getestet mit ESPHome **2026.12.1** auf einem Board Rev. 4.0 ohne den UPS-Teil: Display, Touch, WLAN-Einrichtung und
die Verbindung zu Home Assistant. Noch nicht am Board getestet: echte Lampen mit diesem Beispiel schalten und
`ups.yaml` (nur mit `esphome config` und `esphome compile` geprüft).

Das Bild flackert oder zieht Geisterbilder nach? Siehe den VCOM-Hinweis bei `init_sequence:` in `display-panel.yaml`.

### In Home Assistant einbinden

1. Meist findet Home Assistant das Panel von selbst
   (*Einstellungen → Geräte & Dienste*). Sonst die Integration **ESPHome**
   mit der IP-Adresse des Panels hinzufügen.
2. Den `api_encryption_key` aus deiner `secrets.yaml` eingeben.
3. **Wichtig:** In der ESPHome-Integration beim Panel auf *Konfigurieren*
   klicken und **„Dem Gerät erlauben, Home-Assistant-Aktionen auszuführen“**
   einschalten. Sonst zeigen die Licht-Kacheln zwar den Zustand, schalten aber nichts.

### Eigene Entities eintragen

Ganz oben in `display-panel.yaml`:

```yaml
substitutions:
  light_1_entity: light.example_1      # <- deine Lampe
  light_1_name: "Ceiling light"        # <- Text auf der Kachel
  light_2_entity: light.example_2
  light_2_name: "Floor lamp"
  temperature_entity: sensor.example_temperature
  humidity_entity: sensor.example_humidity
```

Die Entity-IDs findest du in Home Assistant unter
*Einstellungen → Geräte & Dienste → Entitäten*.

Mehr Lampen oder weitere Seiten: in `display-panel/ui-example.yaml` ändern. Alles, was du
für eine weitere Lampe ergänzen musst, ist mit `LIGHT LIST` markiert. Die
[ESPHome-LVGL-Doku](https://esphome.io/components/lvgl/) erklärt alle Bausteine.

### KI und Haftung

Die Software wurde mit Hilfe von KI geschrieben. Sie wird ohne jede Gewährleistung bereitgestellt. Ich übernehme keine Haftung für Schäden jeglicher Art. Nutzung auf eigene Gefahr.

### Lizenz

Die YAML-Dateien dieses Projekts: MIT (siehe `LICENSE`).

Fremde Teile:

| Teil | Lizenz | Im Repo? |
|---|---|---|
| Material Design Icons (`fonts/mdi.ttf`, Pictogrammers) | Apache 2.0, siehe `fonts/LICENSE-mdi.txt` | ja, unverändert |
| Schrift Inter (Rasmus Andersson) | SIL Open Font License 1.1 | nein, ESPHome lädt sie beim Kompilieren von Google Fonts |
| ESPHome | MIT (Python) / GPLv3 (C++-Laufzeit) | nein |
| LVGL | MIT | nein, Teil von ESPHome |

Das Repo enthält keine kompilierte Firmware. Wer eine kompilierte `.bin`
weitergibt, muss die GPLv3 der ESPHome-Laufzeit beachten.
