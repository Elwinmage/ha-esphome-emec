# ha-esphome-emec
> <a href="https://elwinmage.github.io/elwintech/de/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Teil von [**ElwinTech**](https://elwinmage.github.io/elwintech/de/) — das ganze Haus in Home Assistant, mit seiner animierten 3D-Ansicht: Gebäude, Wasser, Aquarium, Wartung und Infrastruktur.

[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-esphome-emec.svg?style=flat-square)](https://github.com/Elwinmage/ha-esphome-emec/commits/main)
[![ESPHome](https://img.shields.io/badge/ESPHome-external%20component-blue.svg?style=flat-square)](https://esphome.io/components/external_components.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Verfügbare Sprachen:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

**Externe ESPHome-Komponente zum Überwachen und Steuern eines EMEC-WDPHRH-pH-/Redox-
Poolreglers (Dosierpumpen) über RS-485, nativ in Home Assistant — ohne
Cloud, ohne Gateway, ohne Pi.**

Der ESP32 hängt am RS-485-Bus wie das EMEC-BT-ETH-Gateway (und kann
neben ihm betrieben werden). Er liest die aktuellen
pH-/Redox-Werte, die Alarme und sämtliche Einstellungen und stellt alle schreibbaren
Parameter (Sollwerte, Dosierprozente, Betriebsarten, Alarme, Durchfluss, digitale
Eingänge…) als gewöhnliche ESPHome-Entitäten bereit.

Sie ist das ESPHome-Gegenstück zur EMEC-Unterstützung in
[ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge): dasselbe
per Reverse Engineering ermittelte Protokoll, dieselben Entitäten, nur dass alles auf dem ESP läuft, statt
über ein USR-TCP232-Gateway und eine Home-Assistant-Integration zu gehen.

> **Stand.** Die Protokollschicht ist eine Portierung derjenigen, die in `ha-usr-modbus-bridge` (v1.4.x)
> produktiv läuft. Diese Komponente wurde gegen
> einen simulierten Regler validiert (Unit-Test + vollständiger ESPHome-`host`-Build, angesteuert über
> die native API), **noch nicht an einem echten WDPHRH von einem ESP32 aus**. Prüfen Sie zuerst
> die Messwerte, bevor Sie sich auf die Schreibzugriffe verlassen, und geben Sie bitte Rückmeldung.

---

## Inhaltsverzeichnis

- [Funktionsweise](#funktionsweise)
- [Hardware](#hardware)
- [Verdrahtung](#verdrahtung)
- [Verwendung in Ihrem ESPHome-YAML](#verwendung-in-ihrem-esphome-yaml)
- [Konfigurationsreferenz](#konfigurationsreferenz)
- [Entitäten](#entitäten)
- [Filter für auffällige Messwerte](#filter-für-auffällige-messwerte)
- [Hinweise zum Protokoll](#hinweise-zum-protokoll)
- [Fehlerbehebung](#fehlerbehebung)
- [Testen ohne den Regler](#testen-ohne-den-regler)
- [Danksagung](#danksagung)
- [Lizenz](#lizenz)

---

## Funktionsweise

Der WDPHRH spricht ein **ASCII-Protokoll der ERMES-Familie**, kein Modbus. An
diesem Bus **ist der ESP der Master**:

- er sendet **alle 500 ms einen Heartbeat** — ohne ihn antwortet der Regler nicht
  mehr;
- bei jedem `update_interval` führt er einen **Lesezyklus** der 11 Lesebefehle aus
  (`valuer`, `setpntr`, `allrmr`…) und veröffentlicht, was sich geändert hat;
- eine Einstellungsänderung ist ein **Lesen-Ändern-Schreiben**: Die Gruppe wird frisch gelesen, ein
  Feld ersetzt, die ganze Gruppe zurückgeschrieben und dann erneut gelesen. Die
  Entität zeigt den neuen Wert erst, wenn der Regler ihn bestätigt hat, sodass
  ein abgelehnter Schreibzugriff nie einen falschen Wert in Home Assistant hinterlässt.

Abfragen werden immer direkt nach einem Heartbeat gesendet, und es wird nichts übertragen,
während der Regler spricht; der 500-ms-Takt wird also nie gestört.

Alles läuft lokal auf dem ESP; Home Assistant sieht nur gewöhnliche ESPHome-
Entitäten über die native API.

---

## Hardware

- **Ein beliebiger ESP32** (klassisch, S2, S3, C3, P4…).
- Ein **RS-485-Transceiver**. **Dringend empfohlen: ein Modul mit automatischer Richtungsumschaltung**,
  etwa auf Basis des **MAX13487E** — es hat nur `VCC / TXD / RXD / GND`
  (keinen DE/RE-Pin) und schaltet die Richtung selbst um.
  - Vermeiden Sie einen einfachen 5-V-**MAX485**, der von 3,3-V-Logik angesteuert wird: Sein RO-Ausgang führt 5 V
    (für die meisten ESP32-Pins nicht sicher).
- Versorgen Sie den Transceiver mit **3,3 V**, damit seine RO/RXD-Leitung für den ESP sicher ist.

### Ein eigener Bus

- Der Regler braucht seinen **eigenen RS-485-Bus**: 38400 Baud und ein Frame alle
  500 ms lassen sich nicht mit einem Modbus-RTU-Bus teilen.
- Das EMEC-**BT-ETH-Modul kann angeschlossen bleiben** (Nimbus / MyEmec funktioniert
  weiter), genau wie neben einem USR-TCP232 mit
  `ha-usr-modbus-bridge`. Die Komponente sendet nie, solange der Bus belegt ist,
  und wiederholt eine Abfrage, deren Antwort verloren ging.

---

## Verdrahtung

```
ESP32 TX  (e.g. GPIO17) ──→ module TXD (DI)
ESP32 RX  (e.g. GPIO16) ←── module RXD (RO)
3.3V                    ──→ module VCC
GND                     ──── module GND
module A (D+)           ──── controller pin 1  (A = RS-485 +)
module B (D-)           ──── controller pin 2  (B = RS-485 −)
```

Hinweise:
- Wenn der Regler nie antwortet, sind **A/B höchstwahrscheinlich vertauscht** — tauschen Sie
  einfach die beiden Busadern (der Versuch ist gefahrlos).
- Mit einem Modul mit automatischer Richtungsumschaltung setzen Sie `flow_control_pin` im
  `uart:`-Block **nicht**.
- Bei einem langen Kabel den Bus an beiden Enden mit 120 Ω abschließen.

---

## Verwendung in Ihrem ESPHome-YAML

Holen Sie die Komponente direkt von GitHub — nichts muss von Hand kopiert werden:

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/Elwinmage/ha-esphome-emec
      ref: main
    components: [emec]

uart:
  id: rs485
  tx_pin: GPIO17
  rx_pin: GPIO16
  baud_rate: 38400        # enforced: the component refuses any other setting
  rx_buffer_size: 512

emec:
  id: wdphrh
  uart_id: rs485

sensor:
  - platform: emec
    emec_id: wdphrh
    ph:
      name: "pH"
    redox:
      name: "Redox"

binary_sensor:
  - platform: emec
    emec_id: wdphrh
    alarm_ph_empty:
      name: "pH- reservoir empty"
    alarm_chlorine_empty:
      name: "Chlorine reservoir empty"
    alarm_no_flow:
      name: "No flow"

number:
  - platform: emec
    emec_id: wdphrh
    ph_high_setpoint:
      name: "pH high setpoint"
    redox_low_setpoint:
      name: "Redox low setpoint"
```

Jede Entität ist optional: Deklarieren Sie nur die gewünschten. Eine vollständige Datei mit allen
Entitäten finden Sie in [`example.yaml`](../../example.yaml).

Lieber eine lokale Kopie statt Git? Legen Sie `components/emec/` neben Ihr YAML
und verwenden Sie:

```yaml
external_components:
  - source:
      type: local
      path: components
    components: [emec]
```

---

## Konfigurationsreferenz

### `emec:` (Hub)

| Option | Standard | Beschreibung |
|--------|----------|--------------|
| `uart_id` | — | Die ID des `uart:`-Busses (muss 38400 8N1 sein). |
| `address` | `1` | RS-485-Slave-Adresse des Reglers (1–99). |
| `update_interval` | `10s` | Periode des vollständigen Lesezyklus. |
| `heartbeat_interval` | `500ms` | Keepalive-Periode. Unverändert lassen, sofern Sie es nicht besser wissen. |
| `startup_delay` | `2s` | Phase nur mit Heartbeat nach dem Start, vor der ersten Abfrage. |
| `prefix` | `"34"` | Präfix der Protokollfamilie, 2 Zeichen. |
| `ph_filter` | `threshold: 1.0`, `max_outliers: 3` | Filter für auffällige pH-Messwerte, siehe [unten](#filter-für-auffällige-messwerte). `threshold: 0` schaltet ihn ab. |
| `redox_filter` | `threshold: 50`, `max_outliers: 3` | Dasselbe für Redox (Schwelle in mV). |
| `tau` | `0` | Schlussfeld des `paramw`-Schreibbefehls. Es lässt sich nicht zurücklesen, daher wird dieser Wert bei jeder Änderung von *Passcode / Einschaltverzögerung / Priorität* mitgesendet. |

Es lassen sich mehrere Regler (jeder an seiner eigenen UART) deklarieren: Geben Sie jedem `emec:`-Block
eine `id` und verweisen Sie in den Plattformen mit `emec_id` darauf.

### Plattformen

Jede Plattform nimmt `emec_id` sowie beliebige der unter
[Entitäten](#entitäten) aufgeführten Schlüssel; jeder Schlüssel akzeptiert die üblichen ESPHome-Optionen seines
Entitätstyps (`name`, `icon`, `filters`, `disabled_by_default`…).

Die Schaltfläche `sync_clock` benötigt zusätzlich `time_id` (eine beliebige ESPHome-`time:`-
Quelle).

---

## Entitäten

### `sensor`

| Schlüssel | Beschreibung |
|-----------|--------------|
| `ph` | Aktueller pH-Wert |
| `redox` | Aktueller Redox-Wert (mV) |
| `service_hours` | Betriebsstundenzähler (h) |
| `service_offset` | Service-Offset |
| `valuer_field3`, `valuer_field4` | Rohe, noch nicht verstandene Felder der `valuer`-Antwort |

### `binary_sensor`

| Schlüssel | Beschreibung |
|-----------|--------------|
| `connected` | Der Regler beantwortet den Lesezyklus |
| `alarm_ph_empty` | pH--Behälter leer (Alarmbit `a1`) |
| `alarm_chlorine_empty` | Chlorbehälter leer (`a2`) |
| `alarm_no_flow` | Kein Durchfluss (`a3`) |
| `standby` | Standby (`a8`) |
| `ph_outlier_alarm` | Der pH-Wert blieb länger auffällig, als der Filter toleriert |
| `redox_outlier_alarm` | Der Redox-Wert blieb länger auffällig, als der Filter toleriert |
| `alarm_4` … `alarm_7` | Nicht identifizierte Alarmbits |
| `output_1` … `output_3` | Zustände der Ausgänge |
| `dosing_alarm_ph_enabled`, `dosing_alarm_redox_enabled` | Schwelle des Dosieralarms > 0 |
| `probe_failure_ph_enabled`, `probe_failure_redox_enabled` | Schwelle für Sondenausfall > 0 |

### `number` (alle schreibbar)

| Schlüssel | Bereich | Geschrieben über |
|-----------|---------|------------------|
| `ph_high_setpoint`, `ph_low_setpoint` | 0,00 – 14,00, Schrittweite 0,05 | `setpnw` |
| `ph_high_dose`, `ph_low_dose` | 0 – 100 % | `setpnw` |
| `ph_waiting_time` | 0 – 99 min | `setpnw` |
| `redox_low_setpoint`, `redox_high_setpoint` | 0 – 999 mV, Schrittweite 5 | `setpnw` |
| `redox_low_dose`, `redox_high_dose` | 0 – 100 % | `setpnw` |
| `redox_waiting_time` | 0 – 99 min | `setpnw` |
| `max_strokes_ph`, `max_strokes_redox` | 1 – 180 P/m | `setskw` |
| `passcode` | 0 – 9999 | `paramw` |
| `feeding_delay` | 0 – 60 min | `paramw` |
| `dosing_alarm_ph_threshold`, `dosing_alarm_redox_threshold` | 0 (aus) oder ≥ 1 min | `alldow` |
| `probe_failure_ph_threshold`, `probe_failure_redox_threshold` | 0 (aus) oder 100 – 250 min | `allprw` |
| `flow_time` | 0 – 99 min | `flowsw` |

### `select` (alle schreibbar)

| Schlüssel | Optionen | Geschrieben über |
|-----------|----------|------------------|
| `ph_working_mode`, `redox_working_mode` | `PROPORTIONAL` / `ON/OFF` | `setpnw` |
| `priority_mode` | `No priority` / `pH priority` / `Redox priority` | `paramw` |
| `flow_mode` | `Disable` / `Reverse` / `Direct` | `flowsw` |
| `probe_failure_ph_mode`, `probe_failure_redox_mode` | `DOSE` / `STOP` | `allprw` |
| `dosing_alarm_ph_mode`, `dosing_alarm_redox_mode` | `DOSE` / `STOP` | `alldow` |

### `switch`

| Schlüssel | Beschreibung | Geschrieben über |
|-----------|--------------|------------------|
| `standby_input_nc` | Der digitale Standby-Eingang ist ein Öffner (aus = Schließer) | `diginw` |
| `ph_level_input_nc` | Der pH-Füllstandseingang ist ein Öffner | `diginw` |
| `redox_level_input_nc` | Der Redox-Füllstandseingang ist ein Öffner | `diginw` |

### `button`

| Schlüssel | Beschreibung | Geschrieben über |
|-----------|--------------|------------------|
| `reset_alarms` | Löscht die gespeicherten Alarme und schaltet den Filter für auffällige Messwerte wieder scharf | `resalw` |
| `sync_clock` | Überträgt die Uhrzeit des ESP an den Regler (benötigt `time_id`) | `clockw` |

---

## Filter für auffällige Messwerte

Eine Sonde oder ein langes Kabel liefert manchmal für ein oder zwei
Messungen einen unsinnigen Wert. Die aktuellen Sensoren `ph` und `redox` werden gegen den **letzten
normalen Messwert** gefiltert:

1. ein Messwert, der höchstens `threshold` davon abweicht, ist normal: Er wird veröffentlicht und wird
   zur neuen Referenz (langsamen Drifts wird gefolgt);
2. ein weiter entfernter Messwert wird **ignoriert** (nicht veröffentlicht, der Sensor behält seinen
   letzten Wert) und eine Warnung wird protokolliert;
3. kehren die Messwerte innerhalb von `max_outliers` Messungen zur Normalität zurück, wird der
   Ausreißer einfach verworfen;
4. liegen sie nach `max_outliers` Messungen noch immer daneben, gilt die Abweichung als
   echt: `ph_outlier_alarm` / `redox_outlier_alarm` geht auf **ON** und
   die Messwerte werden wieder veröffentlicht, damit Sie den tatsächlichen Wert sehen.

Der Alarm geht von selbst auf OFF, sobald der Wert wieder höchstens
`threshold` vom letzten normalen Messwert entfernt ist. Ist das neue Niveau erwartet (Sonde
getauscht oder kalibriert), drücken Sie **Reset alarms**: Der aktuelle Messwert wird
zur neuen Referenz.

Mit den Standardwerten (`±1.0` pH, `±50 mV`, `max_outliers: 3`) und einem
`update_interval` von 10 s muss eine Abweichung 40 s (4 Messungen) andauern, um den
Alarm auszulösen.

```yaml
emec:
  id: wdphrh
  uart_id: rs485
  ph_filter:
    threshold: 1.0     # pH units, 0 = disabled
    max_outliers: 3    # off readings dropped before the alarm
  redox_filter:
    threshold: 50      # mV, 0 = disabled
    max_outliers: 3
```

Der Filter wirkt nur auf das, was veröffentlicht wird: Der Regler regelt weiterhin anhand
seiner eigenen Messwerte.

---

## Hinweise zum Protokoll

- Bus: **38400 8N1**, ASCII-Frames.
- Heartbeat: `34tb00 #0#\r\n` etwa alle 500 ms.
- Abfrage: `3401<cmd>\r\r` — beachten Sie das **doppelte CR**.
- Leseantwort: `34gpd01&WD#f1#f2#…#<cmd>end\r`.
- Schreiben: `3401<cmd><payload><cmd>end\r\r`, wobei die Nutzdaten aus den gelesenen Feldern bestehen,
  **ohne `#`** aneinandergehängt und jeweils mit Nullen auf ihre feste Breite aufgefüllt.
- Schreibbestätigung: `34gpd01&<cmd>okend\r`; ein Frame, der `no#` … `end` enthält, ist eine
  Ablehnung.

```
→ 3401setpntr\r\r
← 34gpd01&WD#0770#0730#040#000#00#0#0630#0670#050#000#00#0#setpntrend\r

→ 3401setpnw0760073004000000006300670050000000setpnwend\r\r
← 34gpd01&setpnwokend\r
```

Der Feldaufbau jedes Befehls ist am Anfang von
[`components/emec/emec_protocol.h`](../../components/emec/emec_protocol.h) dokumentiert, das
reines C++ ohne ESPHome-Abhängigkeit ist.

---

## Fehlerbehebung

Setzen Sie `logger: level: DEBUG`, um alle 30 s eine Buszeile zu erhalten:

```
[emec]: bus: rx 5120 bytes / 233 frames, tx 310 frames, 110 replies, 0 timeouts
```

| Symptom | Wahrscheinliche Ursache / Abhilfe |
|---------|-----------------------------------|
| `controller not answering`, `rx 0 bytes` | Es wird nichts empfangen: RX-Pin nicht mit RO/RXD des Moduls verbunden, Modul ohne Versorgung oder Bus nicht angeschlossen. Mit einem Modul mit automatischer Richtungsumschaltung sehen Sie normalerweise zumindest das Echo Ihrer eigenen Frames. |
| `rx` steigt, aber `0 replies` | **A/B vertauscht** oder falsche `address`. |
| Messwerte in Ordnung, `write … failed (rejected or no ACK)` | Der Regler hat den Wert abgelehnt (z. B. eine Sondenausfall-Schwelle zwischen 1 und 99) oder mit `#no#change` geantwortet. Prüfen Sie, ob das Bedienfeld den Wert annimmt. |
| Gelegentliche `timeouts` | Harmlos: Jede Abfrage wird wiederholt, und die Entitäten behalten ihren letzten Wert. |
| `write refused: … out of range or queue full` | Der Wert passt nicht in das Feld, oder es stehen mehr als 16 Schreibzugriffe an. |

---

## Testen ohne den Regler

Der Protokollkern wird abseits der Zielhardware per Unit-Test gegen einen simulierten Regler geprüft:

```bash
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_protocol.cpp -o /tmp/emec_test && /tmp/emec_test
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_filter.cpp -o /tmp/emec_filter && /tmp/emec_filter
```

[`tests/pump_simulator.py`](../../tests/pump_simulator.py) emuliert einen WDPHRH auf einem
Pseudoterminal, sodass sich die gesamte Komponente in einem ESPHome-`host:`-Build
ausführen lässt (`uart: port: /tmp/emec_pty`):

```bash
python3 tests/pump_simulator.py --link /tmp/emec_pty --values /tmp/emec_values
echo "7.23 655" > /tmp/emec_values   # edit while it runs to inject spikes
```

---

## Danksagung

- Das Protokoll wurde per Reverse Engineering ermittelt, indem das EMEC-BT-ETH-Gateway am
  RS-485-Bus mitgeschnitten und jedes Feld mit der Nimbus-/MyEmec-Oberfläche abgeglichen wurde.
- Begleitprojekt für ein USR-TCP232-Gateway + eine Home-Assistant-Integration:
  [ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge).
- Derselbe Ansatz für Hayward-/Silverline-Wärmepumpen:
  [ha-esphome-hayward](https://github.com/Elwinmage/ha-esphome-hayward).

---

## Lizenz

MIT — siehe [LICENSE](../../LICENSE).
