# SmartCirc

## Smart Circulation Pump

Selbstlernende Steuerung der Warmwasser-Zirkulationspumpe, gebaut mit ESPHome auf einem CYD (Sunton ESP32-2432S024R, 2,4", 320×240, Touch). Zwei DS18B20-Sensoren an Vorlauf (Outlet) und Rücklauf (Return) erkennen, wann ein Wasserhahn geöffnet wird, lernen daraus ein Wochenmuster und starten die Pumpe vorausschauend. Bedient wird das Gerät am Touchdisplay oder über Home Assistant.

Komplett in nativem ESPHome-YAML (globals/script/lambda) umgesetzt, ohne custom C++ `external_component`.

## Funktionen im Überblick

- Erkennt einen geöffneten Wasserhahn am Temperaturanstieg des Vorlauf-Sensors und startet die Pumpe
- Lernt daraus eine 7×48-Matrix (Wochentag × Halbstunden-Slot) und startet die Pumpe künftig vorausschauend per Zeitplan
- ECO-Level als einziger Regler: bestimmt, wie aggressiv vorausschauend gepumpt wird
- Erkennt eine Legionellen-Desinfektion des Boilers und spült dabei die ganze Leitung durch
- Thermische Stagnationsspülung im Sommerbetrieb, wenn der Rücklauf durch Wärmeleitung mitgeheizt wird
- Anti-Stagnation: wöchentlicher Kurzlauf, falls die Pumpe deaktiviert ist oder niemand zuhause war
- Urlaubsmodus: nach 24 h ohne Wasserzapfung werden Zeitplan und Desinfektionserkennung ausgesetzt
- Energie- und Dauer-Tracking je Pumpenzyklus
- Touchscreen-GUI (Hauptbildschirm + Lernmatrix-Tagesansicht) und vollständige Einbindung in Home Assistant

## Hauptbildschirm

Oben der Titel und ein ENABLED/DISABLED-Hinweis, darunter Vorlauf- und Rücklauftemperatur, in der Mitte der aktuelle Status (`Standby`, `Running: <Grund>` oder `Disabled`) sowie das aktuelle ECO-Level. Unten stehen WLAN-Signal und, falls aktiv, der Hinweis „Vacation Mode“. Ein farbiger Streifen am oberen Rand und die RGB-LED des CYD zeigen den Zustand zusätzlich per Farbe (die LED lässt sich über den Schalter **Status LED** komplett abschalten):

| Zustand | Farbe |
|---|---|
| Standby | Blau |
| Läuft (jeder Grund außer Desinfektion) | Orange |
| Desinfektion | Magenta |
| Deaktiviert | Grau |

Unten vier Tasten:

| Taste | Funktion |
|---|---|
| START | Manuellen Lauf starten, oder die laufende Pumpe stoppen |
| PUMP | Pumpe insgesamt ein-/ausschalten (Circulation Pump Enable) |
| LEARN | Lernen der Zapfzeiten ein-/ausschalten |
| MATRIX | Öffnet die Lernmatrix-Tagesansicht |

Die Beschriftungen der Tasten sind - wie der gesamte Touchscreen - bewusst auf Englisch.

## Lernmatrix-Tagesansicht

Zeigt die gelernten Werte eines Wochentags als 24 Stunden-Segmente (0-24 Uhr, je der höhere der beiden zugrunde liegenden Halbstunden-Werte - für das 2,4"-Display übersichtlicher als 48 schmale Balken), eingefärbt nach Intensität:

| Farbe | Wertebereich |
|---|---|
| Dunkelgrau | 0 |
| Blau | 1-49 |
| Grün | 50-119 |
| Orange | 120-189 |
| Rot | 190-255 |
| Gelb | ≥ aktuellem ECO-Level (dieser Slot würde die Pumpe per Zeitplan starten) |

Mit `<`/`>` zwischen den Wochentagen blättern, `BACK` oder ein Tipp außerhalb der Tasten führt zum Hauptbildschirm zurück. Die Ansicht ist reine Anzeige - editiert wird die Matrix nur über Home Assistant/Web-UI (siehe unten).

## Wie die Erkennung funktioniert

Die 40 cm Leitung zwischen Boiler-Austritt und Vorlauf-Sensor kühlt im Stillstand ab. Öffnet jemand einen Hahn, fließt frisches warmes Wasser durch diese Leitung, und der Sensor sieht einen **Anstieg**. Steigt die Temperatur mit mindestens 0,010 °C/s und hat sich 15 Sekunden lang ununterbrochen um mindestens die Schwelle „Outlet Rise Threshold“ erhöht, gilt der Zapfvorgang als bestätigt: die Pumpe startet (falls nicht schon innerhalb der letzten 30 Minuten gelaufen) und der aktuelle Lernmatrix-Slot wird um 40 erhöht (gedeckelt bei 255). Einmal täglich verlieren alle Slots 2 % ihres Werts, damit alte Muster irgendwann ganz verschwinden.

Die Pumpe stoppt, sobald sie mindestens 30 s gelaufen ist und der Rücklauf um die „Return Rise Target“ gestiegen ist (Sicherheits-Maximum: 480 s). Eine Desinfektion (Vorlauf weit über der gelernten Boiler-Temperatur) lässt die Pumpe die vollen 480 s durchlaufen; eine thermische Stagnation (Rücklauf warm, aber kaum noch Differenz zum Vorlauf) löst einen kurzen Spülgang aus.

## Home Assistant

Das Gerät stellt unter anderem bereit:

- **Circulation Pump Enable**, **Learning Enabled**, **Status LED** (Schalter)
- **Outlet Rise Threshold**, **Return Rise Target**, **Minimum Return Temp**, **Disinfection Temp Rise**, **Pump Flow Rate**, **ECO Level**, **Display Brightness** (Regler, Bereich Konfiguration)
- **Run Circulation Pump**, **Save Learning Matrix**, **Reset Learning Matrix**, **Factory Reset**, **Restart**, **Restart (Safe Mode)** (Tasten)
- Matrix-Editor: **Matrix Edit Day/From/To/Mode/Value** (Auswahl/Regler) und **Matrix Edit Apply** (Taste) - siehe unten
- **Outlet Temperature**, **Return Temperature**, **Last Cycle Energy**, **Last Cycle Duration** (Sensoren)
- **Pump Status**, **System Mode**, **Learning Matrix JSON** (Textsensoren)
- Diagnose: **Uptime**, **WiFi Signal (dBm/%)**, **Reset Reason**, **ESPHome Version**, **Firmware Version**, **SSID**, **IP Address**

### Lernmatrix bearbeiten

Wie im Original über **Matrix Edit Day** (einzelner Tag, `Mon-Fri`, `Sat-Sun` oder `All`), **Matrix Edit From/To** (Zeitfenster) und **Matrix Edit Mode** (`Set`, `Add`, `Subtract`, `Set to ECO level`) sowie **Matrix Edit Value**, angewendet mit der Taste **Matrix Edit Apply**. Beispiel: Tag `Mon-Fri`, Von `06:00`, Bis `08:00`, Modus `Set`, Wert `120` setzt die Werktags-Morgenslots auf 120 - bei ECO-Level 120 startet die Pumpe dann dort automatisch.

Die volle Matrix (7×48 Werte plus ECO-Level) steht als JSON im Textsensor **Learning Matrix JSON**. Da ein Home-Assistant-Status auf 255 Zeichen begrenzt ist, lässt sich der volle Inhalt nur über einen REST-Sensor abholen, der direkt die Web-API des Geräts anspricht:

```yaml
sensor:
  - platform: rest
    name: SmartCirc Lernmatrix
    resource: http://<geräte-ip>/text_sensor/Learning%20Matrix%20JSON
    value_template: "{{ value_json.state }}"
```

## Hardware

| Funktion | Pin |
|---|---|
| 1-Wire (Outlet + Return, ein Bus, je eigene Adresse) | GPIO21 |
| Pumpenrelais | GPIO22 |
| Display/Touch/RGB-LED | wie `../CYD-Alarm-Clock/cyd-alarm-clock.yaml` |

GPIO21/22 sind die einzigen frei verfügbaren, ausgangsfähigen Pins der CYD-Erweiterungsbuchse (die übrigen Pins stecken in Display, Touch, RGB-LED, Lautsprecher und Lichtsensor fest). GPIO35 bleibt frei (input-only, ungenutzt).

Beide DS18B20 hängen am selben Bus und werden über ihre Adresse unterschieden. Nach dem ersten Flashen zeigt das Boot-Log unter „Found devices:“ die gefundenen Adressen - diese in den beiden `address:`-Feldern der Sensoren (`sensor: platform: dallas_temp`) eintragen.

## Installation

Voraussetzung ist ESPHome 2026.11.0 oder neuer.

`secrets.yaml` anlegen (Felder wie in den anderen Projekten dieses Verzeichnisses):

```yaml
wifi_ssid_1: "..."
wifi_password_1: "..."
wifi_ssid_2: "..."         # zweites Netz, optional
wifi_password_2: "..."
wifi_ap_password: "..."    # Fallback-Access-Point, mind. 8 Zeichen
api_encryption_key: "..."  # 32 Byte, base64: openssl rand -base64 32
web_username: "..."
web_password: "..."
```

Beim ersten Mal per USB flashen:

```bash
esphome run smart-circulation-pump.yaml
```

Danach die beiden DS18B20-Adressen aus dem Log eintragen (siehe [Hardware](#hardware)) und neu flashen. Spätere Änderungen gehen per WLAN; Änderungen im Abschnitt `esp32:` erfordern wieder USB.

## Fehlersuche

| Problem | Abhilfe |
|---|---|
| Beide Temperaturen zeigen denselben/falschen Wert | `address:` der beiden `dallas_temp`-Sensoren mit den Werten aus dem Boot-Log abgleichen |
| Streifen oder Bildfehler | `data_rate` im Abschnitt `display:` auf `40MHz` setzen |
| Pumpe startet nie per Zeitplan | ECO-Level senken oder die Lernmatrix-Tagesansicht/das JSON prüfen, ob die Slots die Schwelle erreichen |
| Pumpe startet bei jedem Zapfen, obwohl gerade gelaufen | Normalverhalten: Die Sperre von 30 Minuten seit dem letzten Lauf greift nur für Wasserzug, nicht für manuelle/Zeitplan-Starts |
| Kein Lernen trotz Zapfung | Schalter **Learning Enabled** prüfen und ob die Uhrzeit synchronisiert ist (sntp) |

## Abweichungen vom Original

- Kein rundes AMOLED-Display, keine Rotary-Encoder-Bedienung, kein Smart-Plug - stattdessen ein 320×240-Touchscreen mit angepasster GUI (Hauptseite + Lernmatrix-Tagesansicht) und direktem GPIO-Relais.
- Statt des handgeschriebenen Flash-Formats mit Magic-Word/Version/Checksum nutzt die Lernmatrix ESPHomes eingebauten `globals: restore_value`-Mechanismus.
- Kein physischer Taster: Start/Stopp, Lernen ein/aus und Matrix-Reset sind eigene Bedienelemente statt Tastendruck-Dauer.
- Der Matrix-Editor ist - wie im Original - nur über Home Assistant/Web-UI bedienbar, nicht auf dem Display.
