# ha-esphome-emec
> <a href="https://elwinmage.github.io/elwintech/nl/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Onderdeel van [**ElwinTech**](https://elwinmage.github.io/elwintech/nl/) — het hele huis in Home Assistant, met zijn geanimeerde 3D-weergave: gebouw, water, aquarium, onderhoud en infrastructuur.

[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-esphome-emec.svg?style=flat-square)](https://github.com/Elwinmage/ha-esphome-emec/commits/main)
[![ESPHome](https://img.shields.io/badge/ESPHome-external%20component-blue.svg?style=flat-square)](https://esphome.io/components/external_components.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Beschikbare talen:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](README.nl.md)

**Externe ESPHome-component om een EMEC WDPHRH pH-/redox-
zwembadregelaar (doseerpompen) via RS-485 te bewaken en te bedienen, rechtstreeks in Home Assistant — geen
cloud, geen gateway, geen Pi.**

De ESP32 zit op de RS-485-bus zoals de EMEC BT ETH-gateway dat doet (en kan
ernaast blijven werken). Hij leest de actuele
pH-/redoxwaarden, de alarmen en alle instellingen, en biedt alle schrijfbare
parameters (setpoints, doseerpercentages, werkingsmodi, alarmen, doorstroming, digitale
ingangen…) aan als gewone ESPHome-entiteiten.

Het is de ESPHome-tweeling van de EMEC-ondersteuning in
[ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge): hetzelfde
via reverse engineering achterhaalde protocol, dezelfde entiteiten, maar draaiend op de ESP in plaats van
via een USR-TCP232-gateway en een Home Assistant-integratie.

> **Status.** De protocollaag is een port van de laag die in productie draait
> in `ha-usr-modbus-bridge` (v1.4.x). Deze component is gevalideerd tegen
> een gesimuleerde regelaar (unittest + volledige ESPHome-`host`-build, aangestuurd via
> de native API), **nog niet op een echte WDPHRH vanaf een ESP32**. Controleer eerst
> de meetwaarden voordat je op het schrijven vertrouwt, en laat weten hoe het ging.

---

## Inhoud

- [Hoe het werkt](#hoe-het-werkt)
- [Hardware](#hardware)
- [Bedrading](#bedrading)
- [Gebruik in je ESPHome-YAML](#gebruik-in-je-esphome-yaml)
- [Configuratiereferentie](#configuratiereferentie)
- [Entiteiten](#entiteiten)
- [Filter voor afwijkende metingen](#filter-voor-afwijkende-metingen)
- [Opmerkingen over het protocol](#opmerkingen-over-het-protocol)
- [Problemen oplossen](#problemen-oplossen)
- [Testen zonder de regelaar](#testen-zonder-de-regelaar)
- [Dankbetuiging](#dankbetuiging)
- [Licentie](#licentie)

---

## Hoe het werkt

De WDPHRH spreekt een **ASCII-protocol uit de ERMES-familie**, geen Modbus. Op
deze bus **is de ESP de master**:

- hij stuurt **elke 500 ms een heartbeat** — zonder die heartbeat antwoordt de regelaar
  niet meer;
- bij elke `update_interval` doorloopt hij één **leescyclus** van de 11 leesopdrachten
  (`valuer`, `setpntr`, `allrmr`…) en publiceert hij wat er veranderd is;
- een instelling wijzigen is **lezen-wijzigen-schrijven**: de groep wordt vers gelezen, één
  veld wordt vervangen, de hele groep wordt teruggeschreven en daarna opnieuw gelezen. De
  entiteit toont de nieuwe waarde pas wanneer de regelaar die heeft bevestigd, zodat
  een geweigerde schrijfactie nooit een verkeerde waarde in Home Assistant achterlaat.

Verzoeken worden altijd vlak na een heartbeat verstuurd, en er wordt niets verzonden
terwijl de regelaar aan het woord is; het ritme van 500 ms wordt dus nooit verstoord.

Alles draait lokaal op de ESP; Home Assistant ziet alleen gewone ESPHome-
entiteiten via de native API.

---

## Hardware

- **Om het even welke ESP32** (klassiek, S2, S3, C3, P4…).
- Een **RS-485-transceiver**. **Sterk aanbevolen: een module met automatische richtingsomschakeling**,
  bijvoorbeeld op basis van de **MAX13487E** — die heeft alleen `VCC / TXD / RXD / GND`
  (geen DE/RE-pin) en schakelt zelf van richting.
  - Vermijd een gewone 5 V-**MAX485** die door 3,3 V-logica wordt aangestuurd: de RO-uitgang is 5 V
    (niet veilig voor de meeste ESP32-pinnen).
- Voed de transceiver met **3,3 V**, zodat de RO/RXD-lijn veilig is voor de ESP.

### Een eigen bus

- De regelaar heeft zijn **eigen RS-485-bus** nodig: 38400 baud en elke
  500 ms een frame kunnen geen Modbus RTU-bus delen.
- De EMEC **BT ETH-module mag aangesloten blijven** (Nimbus / MyEmec blijft
  werken), net zoals naast een USR-TCP232 met
  `ha-usr-modbus-bridge`. De component zendt nooit terwijl de bus bezet is
  en herhaalt een verzoek waarvan het antwoord verloren ging.

---

## Bedrading

```
ESP32 TX  (e.g. GPIO17) ──→ module TXD (DI)
ESP32 RX  (e.g. GPIO16) ←── module RXD (RO)
3.3V                    ──→ module VCC
GND                     ──── module GND
module A (D+)           ──── controller pin 1  (A = RS-485 +)
module B (D-)           ──── controller pin 2  (B = RS-485 −)
```

Opmerkingen:
- Antwoordt de regelaar nooit, dan zijn **A/B hoogstwaarschijnlijk verwisseld** — wissel gewoon
  de twee busdraden om (proberen kan geen kwaad).
- Met een module met automatische richtingsomschakeling stel je `flow_control_pin` **niet** in in het
  `uart:`-blok.
- Sluit bij een lange kabel de bus aan beide uiteinden af met 120 Ω.

---

## Gebruik in je ESPHome-YAML

Haal de component rechtstreeks van GitHub — niets om met de hand te kopiëren:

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

Elke entiteit is optioneel: declareer alleen de entiteiten die je wilt. Een volledig bestand met
alle entiteiten staat in [`example.yaml`](../../example.yaml).

Liever een lokale kopie dan Git? Zet `components/emec/` naast je YAML
en gebruik:

```yaml
external_components:
  - source:
      type: local
      path: components
    components: [emec]
```

---

## Configuratiereferentie

### `emec:` (hub)

| Optie | Standaard | Beschrijving |
|-------|-----------|--------------|
| `uart_id` | — | De id van de `uart:`-bus (moet 38400 8N1 zijn). |
| `address` | `1` | RS-485-slave-adres van de regelaar (1–99). |
| `update_interval` | `10s` | Periode van de volledige leescyclus. |
| `heartbeat_interval` | `500ms` | Keepalive-periode. Laat dit zo, tenzij je het beter weet. |
| `startup_delay` | `2s` | Periode met alleen heartbeats na het opstarten, vóór het eerste verzoek. |
| `prefix` | `"34"` | Prefix van de protocolfamilie, 2 tekens. |
| `ph_filter` | `threshold: 1.0`, `max_outliers: 3` | Filter voor afwijkende pH-metingen, zie [verderop](#filter-voor-afwijkende-metingen). `threshold: 0` schakelt het uit. |
| `redox_filter` | `threshold: 50`, `max_outliers: 3` | Hetzelfde voor redox (drempel in mV). |
| `tau` | `0` | Slotveld van de schrijfopdracht `paramw`. Het kan niet worden teruggelezen, dus deze waarde wordt meegestuurd bij elke wijziging van *toegangscode / inschakelvertraging / prioriteit*. |

Er kunnen meerdere regelaars (elk op een eigen UART) worden gedeclareerd: geef elk `emec:`-blok
een `id` en verwijs ernaar met `emec_id` in de platformen.

### Platformen

Elk platform neemt `emec_id` plus om het even welke van de sleutels uit
[Entiteiten](#entiteiten); elke sleutel aanvaardt de standaard ESPHome-opties van zijn
entiteitstype (`name`, `icon`, `filters`, `disabled_by_default`…).

De knop `sync_clock` vereist daarnaast `time_id` (om het even welke ESPHome-`time:`-
bron).

---

## Entiteiten

### `sensor`

| Sleutel | Beschrijving |
|---------|--------------|
| `ph` | Actuele pH |
| `redox` | Actuele redox (mV) |
| `service_hours` | Bedrijfsurenteller (h) |
| `service_offset` | Service-offset |
| `valuer_field3`, `valuer_field4` | Ruwe, nog niet begrepen velden van het `valuer`-antwoord |

### `binary_sensor`

| Sleutel | Beschrijving |
|---------|--------------|
| `connected` | De regelaar beantwoordt de leescyclus |
| `alarm_ph_empty` | pH--vat leeg (alarmbit `a1`) |
| `alarm_chlorine_empty` | Chloorvat leeg (`a2`) |
| `alarm_no_flow` | Geen doorstroming (`a3`) |
| `standby` | Stand-by (`a8`) |
| `ph_outlier_alarm` | De pH bleef langer afwijkend dan het filter toelaat |
| `redox_outlier_alarm` | De redox bleef langer afwijkend dan het filter toelaat |
| `alarm_4` … `alarm_7` | Niet-geïdentificeerde alarmbits |
| `output_1` … `output_3` | Toestanden van de uitgangen |
| `dosing_alarm_ph_enabled`, `dosing_alarm_redox_enabled` | Drempel van het doseeralarm > 0 |
| `probe_failure_ph_enabled`, `probe_failure_redox_enabled` | Drempel voor sondestoring > 0 |

### `number` (allemaal schrijfbaar)

| Sleutel | Bereik | Geschreven via |
|---------|--------|----------------|
| `ph_high_setpoint`, `ph_low_setpoint` | 0,00 – 14,00, stap 0,05 | `setpnw` |
| `ph_high_dose`, `ph_low_dose` | 0 – 100 % | `setpnw` |
| `ph_waiting_time` | 0 – 99 min | `setpnw` |
| `redox_low_setpoint`, `redox_high_setpoint` | 0 – 999 mV, stap 5 | `setpnw` |
| `redox_low_dose`, `redox_high_dose` | 0 – 100 % | `setpnw` |
| `redox_waiting_time` | 0 – 99 min | `setpnw` |
| `max_strokes_ph`, `max_strokes_redox` | 1 – 180 P/m | `setskw` |
| `passcode` | 0 – 9999 | `paramw` |
| `feeding_delay` | 0 – 60 min | `paramw` |
| `dosing_alarm_ph_threshold`, `dosing_alarm_redox_threshold` | 0 (uit) of ≥ 1 min | `alldow` |
| `probe_failure_ph_threshold`, `probe_failure_redox_threshold` | 0 (uit) of 100 – 250 min | `allprw` |
| `flow_time` | 0 – 99 min | `flowsw` |

### `select` (allemaal schrijfbaar)

| Sleutel | Opties | Geschreven via |
|---------|--------|----------------|
| `ph_working_mode`, `redox_working_mode` | `PROPORTIONAL` / `ON/OFF` | `setpnw` |
| `priority_mode` | `No priority` / `pH priority` / `Redox priority` | `paramw` |
| `flow_mode` | `Disable` / `Reverse` / `Direct` | `flowsw` |
| `probe_failure_ph_mode`, `probe_failure_redox_mode` | `DOSE` / `STOP` | `allprw` |
| `dosing_alarm_ph_mode`, `dosing_alarm_redox_mode` | `DOSE` / `STOP` | `alldow` |

### `switch`

| Sleutel | Beschrijving | Geschreven via |
|---------|--------------|----------------|
| `standby_input_nc` | De digitale stand-by-ingang is N.C. (uit = N.O.) | `diginw` |
| `ph_level_input_nc` | De pH-niveau-ingang is N.C. | `diginw` |
| `redox_level_input_nc` | De redox-niveau-ingang is N.C. | `diginw` |

### `button`

| Sleutel | Beschrijving | Geschreven via |
|---------|--------------|----------------|
| `reset_alarms` | Wist de vastgehouden alarmen en zet het filter voor afwijkende metingen opnieuw op scherp | `resalw` |
| `sync_clock` | Stuurt de tijd van de ESP naar de regelaar (vereist `time_id`) | `clockw` |

---

## Filter voor afwijkende metingen

Een sonde of een lange kabel geeft soms een of twee metingen lang een onzinnige
waarde. De actuele sensoren `ph` en `redox` worden gefilterd ten opzichte van de **laatste
normale meting**:

1. een meting binnen `threshold` daarvan is normaal: ze wordt gepubliceerd en wordt
   de nieuwe referentie (trage drift wordt gevolgd);
2. een meting die verder weg ligt wordt **genegeerd** (niet gepubliceerd, de sensor houdt zijn
   laatste waarde) en er wordt een waarschuwing gelogd;
3. worden de metingen binnen `max_outliers` metingen weer normaal, dan wordt de
   piek gewoon weggelaten;
4. wijken ze na `max_outliers` metingen nog steeds af, dan wordt de afwijking als
   echt beschouwd: `ph_outlier_alarm` / `redox_outlier_alarm` gaat **ON** en
   de metingen worden opnieuw gepubliceerd, zodat je de echte waarde ziet.

Het alarm gaat vanzelf OFF zodra de waarde weer binnen
`threshold` van de laatste normale meting komt. Is het nieuwe niveau verwacht (sonde
vervangen of gekalibreerd), druk dan op **Reset alarms**: de huidige meting wordt
de nieuwe referentie.

Met de standaardwaarden (`±1.0` pH, `±50 mV`, `max_outliers: 3`) en een
`update_interval` van 10 s moet een afwijking 40 s (4 metingen) aanhouden om het
alarm te doen afgaan.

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

Het filter werkt alleen op wat wordt gepubliceerd: de regelaar blijft regelen op
zijn eigen metingen.

---

## Opmerkingen over het protocol

- Bus: **38400 8N1**, ASCII-frames.
- Heartbeat: `34tb00 #0#\r\n` ongeveer elke 500 ms.
- Verzoek: `3401<cmd>\r\r` — let op de **dubbele CR**.
- Leesantwoord: `34gpd01&WD#f1#f2#…#<cmd>end\r`.
- Schrijven: `3401<cmd><payload><cmd>end\r\r`, waarbij de payload bestaat uit de gelezen velden,
  **zonder `#`** aan elkaar geplakt en elk met nullen aangevuld tot zijn vaste breedte.
- Schrijfbevestiging: `34gpd01&<cmd>okend\r`; een frame dat `no#` … `end` bevat is een
  weigering.

```
→ 3401setpntr\r\r
← 34gpd01&WD#0770#0730#040#000#00#0#0630#0670#050#000#00#0#setpntrend\r

→ 3401setpnw0760073004000000006300670050000000setpnwend\r\r
← 34gpd01&setpnwokend\r
```

De veldindeling van elke opdracht is gedocumenteerd bovenaan
[`components/emec/emec_protocol.h`](../../components/emec/emec_protocol.h), dat
gewone C++ is zonder ESPHome-afhankelijkheid.

---

## Problemen oplossen

Stel `logger: level: DEBUG` in om elke 30 s een busregel te krijgen:

```
[emec]: bus: rx 5120 bytes / 233 frames, tx 310 frames, 110 replies, 0 timeouts
```

| Symptoom | Waarschijnlijke oorzaak / oplossing |
|----------|-------------------------------------|
| `controller not answering`, `rx 0 bytes` | Er komt niets binnen: RX-pin niet verbonden met RO/RXD van de module, module niet gevoed of bus niet aangesloten. Met een module met automatische richtingsomschakeling zie je normaal ten minste de echo van je eigen frames. |
| `rx` loopt op maar `0 replies` | **A/B verwisseld** of verkeerd `address`. |
| Metingen in orde, `write … failed (rejected or no ACK)` | De regelaar heeft de waarde geweigerd (bv. een sondestoringsdrempel tussen 1 en 99) of antwoordde `#no#change`. Controleer of het frontpaneel de waarde aanvaardt. |
| Af en toe `timeouts` | Onschuldig: elk verzoek wordt herhaald, en de entiteiten houden hun laatste waarde. |
| `write refused: … out of range or queue full` | De waarde past niet in het veld, of er staan meer dan 16 schrijfacties te wachten. |

---

## Testen zonder de regelaar

De protocolkern heeft unittests buiten het doelapparaat, tegen een gesimuleerde regelaar:

```bash
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_protocol.cpp -o /tmp/emec_test && /tmp/emec_test
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_filter.cpp -o /tmp/emec_filter && /tmp/emec_filter
```

[`tests/pump_simulator.py`](../../tests/pump_simulator.py) emuleert een WDPHRH op een
pseudoterminal, waardoor je de hele component kunt draaien in een ESPHome-`host:`-build
(`uart: port: /tmp/emec_pty`):

```bash
python3 tests/pump_simulator.py --link /tmp/emec_pty --values /tmp/emec_values
echo "7.23 655" > /tmp/emec_values   # edit while it runs to inject spikes
```

---

## Dankbetuiging

- Protocol achterhaald via reverse engineering, door de EMEC BT ETH-gateway op de
  RS-485-bus af te luisteren en elk veld te koppelen aan de Nimbus- / MyEmec-interface.
- Zusterproject voor een USR-TCP232-gateway + een Home Assistant-integratie:
  [ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge).
- Dezelfde aanpak voor Hayward- / Silverline-warmtepompen:
  [ha-esphome-hayward](https://github.com/Elwinmage/ha-esphome-hayward).

---

## Licentie

MIT — zie [LICENSE](../../LICENSE).
