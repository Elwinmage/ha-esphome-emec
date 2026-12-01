# ha-esphome-emec
> <a href="https://elwinmage.github.io/elwintech/it/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Fa parte di [**ElwinTech**](https://elwinmage.github.io/elwintech/it/) — tutta la casa in Home Assistant, con la sua vista 3D animata: edificio, acqua, acquario, manutenzione e infrastruttura.

[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-esphome-emec.svg?style=flat-square)](https://github.com/Elwinmage/ha-esphome-emec/commits/main)
[![ESPHome](https://img.shields.io/badge/ESPHome-external%20component-blue.svg?style=flat-square)](https://esphome.io/components/external_components.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Lingue disponibili:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

**Componente esterno ESPHome per monitorare e comandare un regolatore per piscina
pH / Redox EMEC WDPHRH (pompe dosatrici) via RS-485, nativamente in Home Assistant — senza
cloud, senza gateway, senza Pi.**

L'ESP32 sta sul bus RS-485 come il gateway EMEC BT ETH (e può
convivere con esso). Legge i valori
pH / Redox in tempo reale, gli allarmi e tutte le impostazioni, ed espone tutti i parametri
modificabili (setpoint, percentuali di dosaggio, modalità di lavoro, allarmi, flusso, ingressi
digitali…) come normali entità ESPHome.

È il gemello ESPHome del supporto EMEC di
[ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge): stesso
protocollo ricavato con il reverse engineering, stesse entità, ma eseguito sull'ESP invece di
passare da un gateway USR-TCP232 e da un'integrazione Home Assistant.

> **Stato.** Il livello di protocollo è un porting di quello in produzione
> in `ha-usr-modbus-bridge` (v1.4.x). Questo componente è stato validato contro
> un regolatore simulato (test unitario + build ESPHome `host` completa pilotata tramite
> l'API nativa), **non ancora su un vero WDPHRH da un ESP32**. Iniziare
> controllando le letture prima di fare affidamento sulle scritture, e far sapere com'è andata.

---

## Indice

- [Come funziona](#come-funziona)
- [Hardware](#hardware)
- [Cablaggio](#cablaggio)
- [Uso nel proprio YAML ESPHome](#uso-nel-proprio-yaml-esphome)
- [Riferimento di configurazione](#riferimento-di-configurazione)
- [Entità](#entità)
- [Filtro delle letture anomale](#filtro-delle-letture-anomale)
- [Note sul protocollo](#note-sul-protocollo)
- [Risoluzione dei problemi](#risoluzione-dei-problemi)
- [Prove senza il regolatore](#prove-senza-il-regolatore)
- [Riconoscimenti](#riconoscimenti)
- [Licenza](#licenza)

---

## Come funziona

Il WDPHRH parla un **protocollo ASCII della famiglia ERMES**, non Modbus. Su
questo bus **l'ESP è il master**:

- invia un **heartbeat ogni 500 ms** — senza di esso il regolatore smette di
  rispondere;
- a ogni `update_interval` esegue un **ciclo di lettura** degli 11 comandi di lettura
  (`valuer`, `setpntr`, `allrmr`…) e pubblica ciò che è cambiato;
- una modifica di impostazione è una **lettura-modifica-scrittura**: il gruppo viene riletto, un
  campo viene sostituito, l'intero gruppo viene riscritto e poi letto di nuovo. L'entità
  mostra il nuovo valore solo dopo che il regolatore lo ha confermato, quindi
  una scrittura rifiutata non lascia mai un valore errato in Home Assistant.

Le richieste vengono sempre inviate subito dopo un heartbeat, e nulla viene trasmesso
mentre il regolatore sta parlando, così la cadenza di 500 ms non viene mai disturbata.

Tutto gira in locale sull'ESP; Home Assistant vede soltanto normali entità ESPHome
tramite l'API nativa.

---

## Hardware

- **Un ESP32 qualsiasi** (classico, S2, S3, C3, P4…).
- Un **transceiver RS-485**. **Fortemente consigliato: un modulo a direzione automatica**,
  ad esempio basato sul **MAX13487E** — ha soltanto `VCC / TXD / RXD / GND`
  (nessun pin DE/RE) e commuta la direzione da solo.
  - Evitare un semplice **MAX485** a 5 V pilotato da logica a 3,3 V: la sua uscita RO è a 5 V
    (non sicura per la maggior parte dei pin dell'ESP32).
- Alimentare il transceiver a **3,3 V** in modo che la linea RO/RXD sia sicura per l'ESP.

### Un bus dedicato

- Il regolatore ha bisogno del **proprio bus RS-485**: 38400 baud e un frame ogni
  500 ms non possono condividere un bus Modbus RTU.
- Il **modulo EMEC BT ETH può restare collegato** (Nimbus / MyEmec continua a
  funzionare), esattamente come accanto a un USR-TCP232 con
  `ha-usr-modbus-bridge`. Il componente non trasmette mai mentre il bus è occupato
  e ripete una richiesta la cui risposta è andata persa.

---

## Cablaggio

```
ESP32 TX  (e.g. GPIO17) ──→ module TXD (DI)
ESP32 RX  (e.g. GPIO16) ←── module RXD (RO)
3.3V                    ──→ module VCC
GND                     ──── module GND
module A (D+)           ──── controller pin 1  (A = RS-485 +)
module B (D-)           ──── controller pin 2  (B = RS-485 −)
```

Note:
- Se il regolatore non risponde mai, **A/B sono molto probabilmente invertiti** — basta
  scambiare i due fili del bus (provare non comporta rischi).
- Con un modulo a direzione automatica **non** si imposta `flow_control_pin` nel
  blocco `uart:`.
- Su un cavo lungo, terminare il bus con 120 Ω a ciascuna estremità.

---

## Uso nel proprio YAML ESPHome

Prelevare il componente direttamente da GitHub — niente da copiare a mano:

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

Ogni entità è facoltativa: dichiarare solo quelle desiderate. Un file completo, con
tutte le entità, si trova in [`example.yaml`](../../example.yaml).

Meglio una copia locale invece di Git? Mettere `components/emec/` accanto al proprio YAML
e usare:

```yaml
external_components:
  - source:
      type: local
      path: components
    components: [emec]
```

---

## Riferimento di configurazione

### `emec:` (hub)

| Opzione | Predefinito | Descrizione |
|---------|-------------|-------------|
| `uart_id` | — | L'id del bus `uart:` (deve essere 38400 8N1). |
| `address` | `1` | Indirizzo slave RS-485 del regolatore (1–99). |
| `update_interval` | `10s` | Periodo del ciclo di lettura completo. |
| `heartbeat_interval` | `500ms` | Periodo del keepalive. Lasciarlo così, salvo sapere bene cosa si fa. |
| `startup_delay` | `2s` | Periodo di solo heartbeat dopo l'avvio, prima della prima richiesta. |
| `prefix` | `"34"` | Prefisso della famiglia di protocollo, 2 caratteri. |
| `ph_filter` | `threshold: 1.0`, `max_outliers: 3` | Filtro delle letture di pH anomale, vedere [più sotto](#filtro-delle-letture-anomale). `threshold: 0` lo disattiva. |
| `redox_filter` | `threshold: 50`, `max_outliers: 3` | Lo stesso per il Redox (soglia in mV). |
| `tau` | `0` | Campo finale della scrittura `paramw`. Non può essere riletto, quindi questo valore viene inviato a ogni modifica di *codice di accesso / ritardo di alimentazione / priorità*. |

Si possono dichiarare più regolatori (ciascuno sulla propria UART): dare a ogni blocco `emec:`
un `id` e richiamarlo con `emec_id` nelle piattaforme.

### Piattaforme

Ogni piattaforma accetta `emec_id` più una qualsiasi delle chiavi elencate in
[Entità](#entità); ogni chiave accetta le opzioni ESPHome standard del proprio
tipo di entità (`name`, `icon`, `filters`, `disabled_by_default`…).

Il pulsante `sync_clock` richiede inoltre `time_id` (una qualsiasi sorgente `time:`
di ESPHome).

---

## Entità

### `sensor`

| Chiave | Descrizione |
|--------|-------------|
| `ph` | pH in tempo reale |
| `redox` | Redox in tempo reale (mV) |
| `service_hours` | Contatore di servizio (h) |
| `service_offset` | Offset di servizio |
| `valuer_field3`, `valuer_field4` | Campi grezzi, non ancora compresi, della risposta `valuer` |

### `binary_sensor`

| Chiave | Descrizione |
|--------|-------------|
| `connected` | Il regolatore risponde al ciclo di lettura |
| `alarm_ph_empty` | Serbatoio del pH- vuoto (bit di allarme `a1`) |
| `alarm_chlorine_empty` | Serbatoio del cloro vuoto (`a2`) |
| `alarm_no_flow` | Flusso assente (`a3`) |
| `standby` | Standby (`a8`) |
| `ph_outlier_alarm` | Il pH è rimasto anomalo più a lungo di quanto il filtro tolleri |
| `redox_outlier_alarm` | Il Redox è rimasto anomalo più a lungo di quanto il filtro tolleri |
| `alarm_4` … `alarm_7` | Bit di allarme non identificati |
| `output_1` … `output_3` | Stati delle uscite |
| `dosing_alarm_ph_enabled`, `dosing_alarm_redox_enabled` | Soglia dell'allarme di dosaggio > 0 |
| `probe_failure_ph_enabled`, `probe_failure_redox_enabled` | Soglia di guasto sonda > 0 |

### `number` (tutti modificabili)

| Chiave | Intervallo | Scritto tramite |
|--------|------------|-----------------|
| `ph_high_setpoint`, `ph_low_setpoint` | 0,00 – 14,00, passo 0,05 | `setpnw` |
| `ph_high_dose`, `ph_low_dose` | 0 – 100 % | `setpnw` |
| `ph_waiting_time` | 0 – 99 min | `setpnw` |
| `redox_low_setpoint`, `redox_high_setpoint` | 0 – 999 mV, passo 5 | `setpnw` |
| `redox_low_dose`, `redox_high_dose` | 0 – 100 % | `setpnw` |
| `redox_waiting_time` | 0 – 99 min | `setpnw` |
| `max_strokes_ph`, `max_strokes_redox` | 1 – 180 P/m | `setskw` |
| `passcode` | 0 – 9999 | `paramw` |
| `feeding_delay` | 0 – 60 min | `paramw` |
| `dosing_alarm_ph_threshold`, `dosing_alarm_redox_threshold` | 0 (disattivato) o ≥ 1 min | `alldow` |
| `probe_failure_ph_threshold`, `probe_failure_redox_threshold` | 0 (disattivato) o 100 – 250 min | `allprw` |
| `flow_time` | 0 – 99 min | `flowsw` |

### `select` (tutti modificabili)

| Chiave | Opzioni | Scritto tramite |
|--------|---------|-----------------|
| `ph_working_mode`, `redox_working_mode` | `PROPORTIONAL` / `ON/OFF` | `setpnw` |
| `priority_mode` | `No priority` / `pH priority` / `Redox priority` | `paramw` |
| `flow_mode` | `Disable` / `Reverse` / `Direct` | `flowsw` |
| `probe_failure_ph_mode`, `probe_failure_redox_mode` | `DOSE` / `STOP` | `allprw` |
| `dosing_alarm_ph_mode`, `dosing_alarm_redox_mode` | `DOSE` / `STOP` | `alldow` |

### `switch`

| Chiave | Descrizione | Scritto tramite |
|--------|-------------|-----------------|
| `standby_input_nc` | L'ingresso digitale di standby è N.C. (spento = N.A.) | `diginw` |
| `ph_level_input_nc` | L'ingresso di livello pH è N.C. | `diginw` |
| `redox_level_input_nc` | L'ingresso di livello Redox è N.C. | `diginw` |

### `button`

| Chiave | Descrizione | Scritto tramite |
|--------|-------------|-----------------|
| `reset_alarms` | Cancella gli allarmi memorizzati e riarma il filtro delle letture anomale | `resalw` |
| `sync_clock` | Invia l'ora dell'ESP al regolatore (richiede `time_id`) | `clockw` |

---

## Filtro delle letture anomale

Una sonda o un cavo lungo restituiscono a volte un valore assurdo per una o due
letture. I sensori in tempo reale `ph` e `redox` vengono filtrati rispetto all'**ultima
lettura normale**:

1. una lettura entro `threshold` da essa è normale: viene pubblicata e diventa
   il nuovo riferimento (le derive lente vengono seguite);
2. una lettura più lontana viene **ignorata** (non pubblicata, il sensore conserva il suo
   ultimo valore) e viene registrato un avviso;
3. se le letture tornano normali entro `max_outliers` letture, il
   picco viene semplicemente scartato;
4. se dopo `max_outliers` letture sono ancora fuori, lo scostamento viene
   considerato reale: `ph_outlier_alarm` / `redox_outlier_alarm` passa a **ON** e
   le letture vengono di nuovo pubblicate, così da vedere il valore reale.

L'allarme torna a OFF da solo non appena il valore rientra entro
`threshold` dall'ultima lettura normale. Se il nuovo livello è atteso (sonda
sostituita o calibrata), premere **Reset alarms**: la lettura attuale diventa
il nuovo riferimento.

Con i valori predefiniti (`±1.0` pH, `±50 mV`, `max_outliers: 3`) e un
`update_interval` di 10 s, uno scostamento deve durare 40 s (4 letture) per far scattare
l'allarme.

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

Il filtro agisce solo su ciò che viene pubblicato: il regolatore continua a regolare sulle
proprie letture.

---

## Note sul protocollo

- Bus: **38400 8N1**, frame ASCII.
- Heartbeat: `34tb00 #0#\r\n` ogni 500 ms circa.
- Richiesta: `3401<cmd>\r\r` — notare il **doppio CR**.
- Risposta di lettura: `34gpd01&WD#f1#f2#…#<cmd>end\r`.
- Scrittura: `3401<cmd><payload><cmd>end\r\r`, dove il payload è costituito dai campi letti
  concatenati **senza `#`**, ciascuno riempito con zeri fino alla sua larghezza fissa.
- Conferma di scrittura: `34gpd01&<cmd>okend\r`; un frame contenente `no#` … `end` è un
  rifiuto.

```
→ 3401setpntr\r\r
← 34gpd01&WD#0770#0730#040#000#00#0#0630#0670#050#000#00#0#setpntrend\r

→ 3401setpnw0760073004000000006300670050000000setpnwend\r\r
← 34gpd01&setpnwokend\r
```

La disposizione dei campi di ogni comando è documentata all'inizio di
[`components/emec/emec_protocol.h`](../../components/emec/emec_protocol.h), che è
C++ puro, senza dipendenze da ESPHome.

---

## Risoluzione dei problemi

Impostare `logger: level: DEBUG` per ottenere una riga del bus ogni 30 s:

```
[emec]: bus: rx 5120 bytes / 233 frames, tx 310 frames, 110 replies, 0 timeouts
```

| Sintomo | Causa probabile / rimedio |
|---------|---------------------------|
| `controller not answering`, `rx 0 bytes` | Non si riceve nulla: pin RX non collegato a RO/RXD del modulo, modulo non alimentato o bus non collegato. Con un modulo a direzione automatica di norma si vede almeno l'eco dei propri frame. |
| `rx` aumenta ma `0 replies` | **A/B invertiti** oppure `address` errato. |
| Letture corrette, `write … failed (rejected or no ACK)` | Il regolatore ha rifiutato il valore (ad esempio una soglia di guasto sonda tra 1 e 99) oppure ha risposto `#no#change`. Verificare che il valore sia accettato dal pannello frontale. |
| `timeouts` occasionali | Innocui: ogni richiesta viene ripetuta e le entità conservano l'ultimo valore. |
| `write refused: … out of range or queue full` | Il valore non entra nel campo, oppure sono in attesa più di 16 scritture. |

---

## Prove senza il regolatore

Il nucleo del protocollo ha test unitari fuori dal dispositivo, contro un regolatore simulato:

```bash
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_protocol.cpp -o /tmp/emec_test && /tmp/emec_test
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_filter.cpp -o /tmp/emec_filter && /tmp/emec_filter
```

[`tests/pump_simulator.py`](../../tests/pump_simulator.py) emula un WDPHRH su uno
pseudo-terminale, il che permette di eseguire l'intero componente in una build ESPHome `host:`
(`uart: port: /tmp/emec_pty`):

```bash
python3 tests/pump_simulator.py --link /tmp/emec_pty --values /tmp/emec_values
echo "7.23 655" > /tmp/emec_values   # edit while it runs to inject spikes
```

---

## Riconoscimenti

- Protocollo ricavato con il reverse engineering, ascoltando il gateway EMEC BT ETH sul
  bus RS-485 e mettendo in relazione ogni campo con l'interfaccia Nimbus / MyEmec.
- Progetto complementare per un gateway USR-TCP232 + un'integrazione Home Assistant:
  [ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge).
- Stesso approccio per le pompe di calore Hayward / Silverline:
  [ha-esphome-hayward](https://github.com/Elwinmage/ha-esphome-hayward).

---

## Licenza

MIT — vedere [LICENSE](../../LICENSE).
