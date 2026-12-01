# ha-esphome-emec
> <a href="https://elwinmage.github.io/elwintech/pl/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Część [**ElwinTech**](https://elwinmage.github.io/elwintech/pl/) — cały dom w Home Assistant, z animowanym widokiem 3D: budynek, woda, akwarium, konserwacja i infrastruktura.

[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-esphome-emec.svg?style=flat-square)](https://github.com/Elwinmage/ha-esphome-emec/commits/main)
[![ESPHome](https://img.shields.io/badge/ESPHome-external%20component-blue.svg?style=flat-square)](https://esphome.io/components/external_components.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Dostępne języki:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

**Zewnętrzny komponent ESPHome do monitorowania i sterowania basenowym sterownikiem
pH / Redox EMEC WDPHRH (pompy dozujące) przez RS-485, natywnie w Home Assistant — bez
chmury, bez bramki, bez Pi.**

ESP32 jest podłączony do magistrali RS-485 tak jak bramka EMEC BT ETH (i może
działać obok niej). Odczytuje bieżące wartości
pH / Redox, alarmy i wszystkie ustawienia oraz udostępnia wszystkie zapisywalne
parametry (nastawy, procenty dozowania, tryby pracy, alarmy, przepływ, wejścia
cyfrowe…) jako standardowe encje ESPHome.

To bliźniak ESPHome obsługi EMEC z
[ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge): ten sam
protokół poznany metodą inżynierii wstecznej, te same encje, ale działające na ESP zamiast
przechodzić przez bramkę USR-TCP232 i integrację Home Assistant.

> **Stan.** Warstwa protokołu to port tej, która działa produkcyjnie
> w `ha-usr-modbus-bridge` (v1.4.x). Komponent został sprawdzony na
> symulowanym sterowniku (test jednostkowy + pełna kompilacja ESPHome `host` sterowana przez
> natywne API), **jeszcze nie na prawdziwym WDPHRH z ESP32**. Zacznij od
> sprawdzenia odczytów, zanim zaczniesz polegać na zapisach, i daj znać, jak poszło.

---

## Spis treści

- [Jak to działa](#jak-to-działa)
- [Sprzęt](#sprzęt)
- [Okablowanie](#okablowanie)
- [Użycie w swoim YAML-u ESPHome](#użycie-w-swoim-yaml-u-esphome)
- [Opis konfiguracji](#opis-konfiguracji)
- [Encje](#encje)
- [Filtr nietypowych odczytów](#filtr-nietypowych-odczytów)
- [Uwagi o protokole](#uwagi-o-protokole)
- [Rozwiązywanie problemów](#rozwiązywanie-problemów)
- [Testowanie bez sterownika](#testowanie-bez-sterownika)
- [Podziękowania](#podziękowania)
- [Licencja](#licencja)

---

## Jak to działa

WDPHRH posługuje się **protokołem ASCII z rodziny ERMES**, a nie Modbusem. Na
tej magistrali **masterem jest ESP**:

- wysyła **heartbeat co 500 ms** — bez niego sterownik przestaje
  odpowiadać;
- co `update_interval` wykonuje jeden **cykl odczytu** 11 poleceń odczytu
  (`valuer`, `setpntr`, `allrmr`…) i publikuje to, co się zmieniło;
- zmiana ustawienia to **odczyt-modyfikacja-zapis**: grupa jest odczytywana na świeżo, jedno
  pole zostaje podmienione, cała grupa jest zapisywana z powrotem, a potem odczytywana ponownie.
  Encja pokazuje nową wartość dopiero wtedy, gdy sterownik ją potwierdzi, więc
  odrzucony zapis nigdy nie zostawia błędnej wartości w Home Assistant.

Zapytania są zawsze wysyłane tuż po heartbeacie i nic nie jest nadawane,
gdy mówi sterownik, więc rytm 500 ms nigdy nie zostaje zakłócony.

Wszystko działa lokalnie na ESP; Home Assistant widzi tylko standardowe encje ESPHome
przez natywne API.

---

## Sprzęt

- **Dowolny ESP32** (klasyczny, S2, S3, C3, P4…).
- **Transceiver RS-485**. **Zdecydowanie zalecany: moduł z automatycznym przełączaniem kierunku**,
  na przykład oparty na **MAX13487E** — ma tylko `VCC / TXD / RXD / GND`
  (bez pinu DE/RE) i sam przełącza kierunek.
  - Unikaj zwykłego 5-woltowego **MAX485** sterowanego logiką 3,3 V: jego wyjście RO ma 5 V
    (niebezpieczne dla większości pinów ESP32).
- Zasilaj transceiver napięciem **3,3 V**, aby jego linia RO/RXD była bezpieczna dla ESP.

### Osobna magistrala

- Sterownik potrzebuje **własnej magistrali RS-485**: 38400 bodów i ramka co
  500 ms nie mogą współdzielić magistrali Modbus RTU.
- **Moduł EMEC BT ETH może pozostać podłączony** (Nimbus / MyEmec nadal
  działa), dokładnie tak jak obok USR-TCP232 z
  `ha-usr-modbus-bridge`. Komponent nigdy nie nadaje, gdy magistrala jest zajęta,
  i ponawia zapytanie, na które odpowiedź zaginęła.

---

## Okablowanie

```
ESP32 TX  (e.g. GPIO17) ──→ module TXD (DI)
ESP32 RX  (e.g. GPIO16) ←── module RXD (RO)
3.3V                    ──→ module VCC
GND                     ──── module GND
module A (D+)           ──── controller pin 1  (A = RS-485 +)
module B (D-)           ──── controller pin 2  (B = RS-485 −)
```

Uwagi:
- Jeśli sterownik nigdy nie odpowiada, **A/B są najpewniej zamienione** — po prostu
  zamień dwa przewody magistrali (próba niczym nie grozi).
- Przy module z automatycznym przełączaniem kierunku **nie** ustawia się `flow_control_pin` w
  bloku `uart:`.
- Przy długim kablu zakończ magistralę rezystorem 120 Ω na każdym końcu.

---

## Użycie w swoim YAML-u ESPHome

Pobierz komponent prosto z GitHuba — niczego nie trzeba kopiować ręcznie:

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

Każda encja jest opcjonalna: zadeklaruj tylko te, których potrzebujesz. Pełny plik ze
wszystkimi encjami znajduje się w [`example.yaml`](../../example.yaml).

Wolisz lokalną kopię zamiast Gita? Umieść `components/emec/` obok swojego YAML-a
i użyj:

```yaml
external_components:
  - source:
      type: local
      path: components
    components: [emec]
```

---

## Opis konfiguracji

### `emec:` (hub)

| Opcja | Domyślnie | Opis |
|-------|-----------|------|
| `uart_id` | — | Identyfikator magistrali `uart:` (musi być 38400 8N1). |
| `address` | `1` | Adres slave RS-485 sterownika (1–99). |
| `update_interval` | `10s` | Okres pełnego cyklu odczytu. |
| `heartbeat_interval` | `500ms` | Okres podtrzymania połączenia. Zostaw bez zmian, chyba że wiesz lepiej. |
| `startup_delay` | `2s` | Okres samego heartbeatu po starcie, przed pierwszym zapytaniem. |
| `prefix` | `"34"` | Prefiks rodziny protokołu, 2 znaki. |
| `ph_filter` | `threshold: 1.0`, `max_outliers: 3` | Filtr nietypowych odczytów pH, zobacz [niżej](#filtr-nietypowych-odczytów). `threshold: 0` go wyłącza. |
| `redox_filter` | `threshold: 50`, `max_outliers: 3` | To samo dla Redox (próg w mV). |
| `tau` | `0` | Końcowe pole zapisu `paramw`. Nie da się go odczytać, więc ta wartość jest wysyłana przy każdej zmianie *kodu dostępu / opóźnienia po załączeniu / priorytetu*. |

Można zadeklarować kilka sterowników (każdy na własnym UART-cie): nadaj każdemu blokowi `emec:`
`id` i odwołuj się do niego przez `emec_id` w platformach.

### Platformy

Każda platforma przyjmuje `emec_id` oraz dowolne z kluczy wymienionych w sekcji
[Encje](#encje); każdy klucz akceptuje standardowe opcje ESPHome swojego
typu encji (`name`, `icon`, `filters`, `disabled_by_default`…).

Przycisk `sync_clock` wymaga dodatkowo `time_id` (dowolne źródło `time:`
ESPHome).

---

## Encje

### `sensor`

| Klucz | Opis |
|-------|------|
| `ph` | Bieżące pH |
| `redox` | Bieżący Redox (mV) |
| `service_hours` | Licznik pracy (h) |
| `service_offset` | Przesunięcie licznika pracy |
| `valuer_field3`, `valuer_field4` | Surowe, jeszcze nierozpoznane pola odpowiedzi `valuer` |

### `binary_sensor`

| Klucz | Opis |
|-------|------|
| `connected` | Sterownik odpowiada na cykl odczytu |
| `alarm_ph_empty` | Zbiornik pH- pusty (bit alarmu `a1`) |
| `alarm_chlorine_empty` | Zbiornik chloru pusty (`a2`) |
| `alarm_no_flow` | Brak przepływu (`a3`) |
| `standby` | Czuwanie (`a8`) |
| `ph_outlier_alarm` | pH pozostawało nietypowe dłużej, niż toleruje filtr |
| `redox_outlier_alarm` | Redox pozostawał nietypowy dłużej, niż toleruje filtr |
| `alarm_4` … `alarm_7` | Niezidentyfikowane bity alarmów |
| `output_1` … `output_3` | Stany wyjść |
| `dosing_alarm_ph_enabled`, `dosing_alarm_redox_enabled` | Próg alarmu dozowania > 0 |
| `probe_failure_ph_enabled`, `probe_failure_redox_enabled` | Próg awarii sondy > 0 |

### `number` (wszystkie zapisywalne)

| Klucz | Zakres | Zapis przez |
|-------|--------|-------------|
| `ph_high_setpoint`, `ph_low_setpoint` | 0,00 – 14,00, krok 0,05 | `setpnw` |
| `ph_high_dose`, `ph_low_dose` | 0 – 100 % | `setpnw` |
| `ph_waiting_time` | 0 – 99 min | `setpnw` |
| `redox_low_setpoint`, `redox_high_setpoint` | 0 – 999 mV, krok 5 | `setpnw` |
| `redox_low_dose`, `redox_high_dose` | 0 – 100 % | `setpnw` |
| `redox_waiting_time` | 0 – 99 min | `setpnw` |
| `max_strokes_ph`, `max_strokes_redox` | 1 – 180 P/m | `setskw` |
| `passcode` | 0 – 9999 | `paramw` |
| `feeding_delay` | 0 – 60 min | `paramw` |
| `dosing_alarm_ph_threshold`, `dosing_alarm_redox_threshold` | 0 (wyłączony) lub ≥ 1 min | `alldow` |
| `probe_failure_ph_threshold`, `probe_failure_redox_threshold` | 0 (wyłączony) lub 100 – 250 min | `allprw` |
| `flow_time` | 0 – 99 min | `flowsw` |

### `select` (wszystkie zapisywalne)

| Klucz | Opcje | Zapis przez |
|-------|-------|-------------|
| `ph_working_mode`, `redox_working_mode` | `PROPORTIONAL` / `ON/OFF` | `setpnw` |
| `priority_mode` | `No priority` / `pH priority` / `Redox priority` | `paramw` |
| `flow_mode` | `Disable` / `Reverse` / `Direct` | `flowsw` |
| `probe_failure_ph_mode`, `probe_failure_redox_mode` | `DOSE` / `STOP` | `allprw` |
| `dosing_alarm_ph_mode`, `dosing_alarm_redox_mode` | `DOSE` / `STOP` | `alldow` |

### `switch`

| Klucz | Opis | Zapis przez |
|-------|------|-------------|
| `standby_input_nc` | Wejście cyfrowe czuwania jest N.C. (wyłączone = N.O.) | `diginw` |
| `ph_level_input_nc` | Wejście poziomu pH jest N.C. | `diginw` |
| `redox_level_input_nc` | Wejście poziomu Redox jest N.C. | `diginw` |

### `button`

| Klucz | Opis | Zapis przez |
|-------|------|-------------|
| `reset_alarms` | Kasuje zatrzaśnięte alarmy i ponownie uzbraja filtr nietypowych odczytów | `resalw` |
| `sync_clock` | Wysyła czas ESP do sterownika (wymaga `time_id`) | `clockw` |

---

## Filtr nietypowych odczytów

Sonda albo długi kabel zwracają czasem absurdalną wartość przez jeden lub dwa
odczyty. Bieżące czujniki `ph` i `redox` są filtrowane względem **ostatniego
normalnego odczytu**:

1. odczyt różniący się od niego o nie więcej niż `threshold` jest normalny: zostaje opublikowany i staje się
   nowym odniesieniem (powolne dryfty są śledzone);
2. odczyt bardziej odległy jest **ignorowany** (nie jest publikowany, czujnik zachowuje
   ostatnią wartość), a w logu pojawia się ostrzeżenie;
3. jeśli odczyty wrócą do normy w ciągu `max_outliers` odczytów,
   skok zostaje po prostu pominięty;
4. jeśli po `max_outliers` odczytach nadal odbiegają, odchylenie zostaje
   uznane za rzeczywiste: `ph_outlier_alarm` / `redox_outlier_alarm` przechodzi w **ON**, a
   odczyty są znów publikowane, aby widać było prawdziwą wartość.

Alarm sam przechodzi w OFF, gdy tylko wartość wróci na odległość nie większą niż
`threshold` od ostatniego normalnego odczytu. Jeśli nowy poziom jest oczekiwany (sonda
wymieniona lub skalibrowana), naciśnij **Reset alarms**: bieżący odczyt staje się
nowym odniesieniem.

Przy wartościach domyślnych (`±1.0` pH, `±50 mV`, `max_outliers: 3`) i
`update_interval` równym 10 s odchylenie musi trwać 40 s (4 odczyty), aby wywołać
alarm.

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

Filtr działa tylko na to, co jest publikowane: sterownik nadal reguluje według
własnych odczytów.

---

## Uwagi o protokole

- Magistrala: **38400 8N1**, ramki ASCII.
- Heartbeat: `34tb00 #0#\r\n` mniej więcej co 500 ms.
- Zapytanie: `3401<cmd>\r\r` — zwróć uwagę na **podwójne CR**.
- Odpowiedź na odczyt: `34gpd01&WD#f1#f2#…#<cmd>end\r`.
- Zapis: `3401<cmd><payload><cmd>end\r\r`, gdzie ładunek to odczytane pola
  sklejone **bez `#`**, każde dopełnione zerami do swojej stałej szerokości.
- Potwierdzenie zapisu: `34gpd01&<cmd>okend\r`; ramka zawierająca `no#` … `end` oznacza
  odrzucenie.

```
→ 3401setpntr\r\r
← 34gpd01&WD#0770#0730#040#000#00#0#0630#0670#050#000#00#0#setpntrend\r

→ 3401setpnw0760073004000000006300670050000000setpnwend\r\r
← 34gpd01&setpnwokend\r
```

Układ pól każdego polecenia jest udokumentowany na początku pliku
[`components/emec/emec_protocol.h`](../../components/emec/emec_protocol.h), który jest
czystym C++ bez zależności od ESPHome.

---

## Rozwiązywanie problemów

Ustaw `logger: level: DEBUG`, aby co 30 s dostawać linię magistrali:

```
[emec]: bus: rx 5120 bytes / 233 frames, tx 310 frames, 110 replies, 0 timeouts
```

| Objaw | Prawdopodobna przyczyna / rozwiązanie |
|-------|---------------------------------------|
| `controller not answering`, `rx 0 bytes` | Nic nie jest odbierane: pin RX niepodłączony do RO/RXD modułu, moduł bez zasilania albo magistrala niepodłączona. Przy module z automatycznym przełączaniem kierunku zwykle widać przynajmniej echo własnych ramek. |
| `rx` rośnie, ale `0 replies` | **Zamienione A/B** albo błędny `address`. |
| Odczyty poprawne, `write … failed (rejected or no ACK)` | Sterownik odrzucił wartość (np. próg awarii sondy między 1 a 99) albo odpowiedział `#no#change`. Sprawdź, czy panel przedni przyjmuje taką wartość. |
| Sporadyczne `timeouts` | Niegroźne: każde zapytanie jest ponawiane, a encje zachowują ostatnią wartość. |
| `write refused: … out of range or queue full` | Wartość nie mieści się w polu albo oczekuje ponad 16 zapisów. |

---

## Testowanie bez sterownika

Rdzeń protokołu ma testy jednostkowe uruchamiane poza urządzeniem, na symulowanym sterowniku:

```bash
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_protocol.cpp -o /tmp/emec_test && /tmp/emec_test
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_filter.cpp -o /tmp/emec_filter && /tmp/emec_filter
```

[`tests/pump_simulator.py`](../../tests/pump_simulator.py) emuluje WDPHRH na
pseudoterminalu, co pozwala uruchomić cały komponent w kompilacji ESPHome `host:`
(`uart: port: /tmp/emec_pty`):

```bash
python3 tests/pump_simulator.py --link /tmp/emec_pty --values /tmp/emec_values
echo "7.23 655" > /tmp/emec_values   # edit while it runs to inject spikes
```

---

## Podziękowania

- Protokół poznany metodą inżynierii wstecznej przez podsłuchiwanie bramki EMEC BT ETH na
  magistrali RS-485 i powiązanie każdego pola z interfejsem Nimbus / MyEmec.
- Projekt towarzyszący dla bramki USR-TCP232 + integracji Home Assistant:
  [ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge).
- To samo podejście dla pomp ciepła Hayward / Silverline:
  [ha-esphome-hayward](https://github.com/Elwinmage/ha-esphome-hayward).

---

## Licencja

MIT — zobacz [LICENSE](../../LICENSE).
