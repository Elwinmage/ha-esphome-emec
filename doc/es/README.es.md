# ha-esphome-emec
> <a href="https://elwinmage.github.io/elwintech/es/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Forma parte de [**ElwinTech**](https://elwinmage.github.io/elwintech/es/) — toda la casa en Home Assistant, con su vista 3D animada: edificio, agua, acuario, mantenimiento e infraestructura.

[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-esphome-emec.svg?style=flat-square)](https://github.com/Elwinmage/ha-esphome-emec/commits/main)
[![ESPHome](https://img.shields.io/badge/ESPHome-external%20component-blue.svg?style=flat-square)](https://esphome.io/components/external_components.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Idiomas disponibles:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

**Componente externo de ESPHome para supervisar y controlar un controlador de piscina
pH / Redox EMEC WDPHRH (bombas dosificadoras) por RS-485, de forma nativa en Home Assistant — sin
nube, sin pasarela, sin Pi.**

El ESP32 se conecta al bus RS-485 igual que la pasarela EMEC BT ETH (y puede
convivir con ella). Lee los valores
de pH / Redox en directo, las alarmas y todos los ajustes, y expone todos los parámetros
modificables (consignas, porcentajes de dosificación, modos de trabajo, alarmas, caudal, entradas
digitales…) como entidades ESPHome estándar.

Es el gemelo ESPHome del soporte EMEC de
[ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge): el mismo
protocolo obtenido por ingeniería inversa, las mismas entidades, pero ejecutado en el ESP en lugar de
pasar por una pasarela USR-TCP232 y una integración de Home Assistant.

> **Estado.** La capa de protocolo es una adaptación de la que funciona en producción
> en `ha-usr-modbus-bridge` (v1.4.x). Este componente se ha validado contra
> un controlador simulado (prueba unitaria + compilación ESPHome `host` completa manejada a través de
> la API nativa), **todavía no en un WDPHRH real desde un ESP32**. Empiece por
> comprobar las lecturas antes de fiarse de las escrituras y, por favor, cuente cómo le ha ido.

---

## Índice

- [Cómo funciona](#cómo-funciona)
- [Hardware](#hardware)
- [Cableado](#cableado)
- [Uso en su YAML de ESPHome](#uso-en-su-yaml-de-esphome)
- [Referencia de configuración](#referencia-de-configuración)
- [Entidades](#entidades)
- [Filtro de lecturas anómalas](#filtro-de-lecturas-anómalas)
- [Notas sobre el protocolo](#notas-sobre-el-protocolo)
- [Solución de problemas](#solución-de-problemas)
- [Pruebas sin el controlador](#pruebas-sin-el-controlador)
- [Créditos](#créditos)
- [Licencia](#licencia)

---

## Cómo funciona

El WDPHRH habla un **protocolo ASCII de la familia ERMES**, no Modbus. En
este bus **el ESP es el maestro**:

- envía un **heartbeat cada 500 ms** — sin él, el controlador deja de
  responder;
- cada `update_interval` ejecuta un **ciclo de lectura** de las 11 órdenes de lectura
  (`valuer`, `setpntr`, `allrmr`…) y publica lo que ha cambiado;
- un cambio de ajuste es una **lectura-modificación-escritura**: el grupo se lee de nuevo, se
  sustituye un campo, se vuelve a escribir el grupo entero y se lee otra vez. La
  entidad solo muestra el nuevo valor cuando el controlador lo ha confirmado, de modo que
  una escritura rechazada nunca deja un valor erróneo en Home Assistant.

Las consultas se envían siempre justo después de un heartbeat, y no se transmite nada
mientras el controlador está hablando, por lo que la cadencia de 500 ms nunca se altera.

Todo se ejecuta localmente en el ESP; Home Assistant solo ve entidades ESPHome
estándar a través de la API nativa.

---

## Hardware

- **Cualquier ESP32** (clásico, S2, S3, C3, P4…).
- Un **transceptor RS-485**. **Muy recomendable: un módulo de dirección automática**,
  por ejemplo uno basado en el **MAX13487E** — solo tiene `VCC / TXD / RXD / GND`
  (sin pin DE/RE) y cambia de sentido por sí solo.
  - Evite un simple **MAX485** de 5 V gobernado con lógica de 3,3 V: su salida RO es de 5 V
    (no es segura para la mayoría de los pines del ESP32).
- Alimente el transceptor a **3,3 V** para que su línea RO/RXD sea segura para el ESP.

### Un bus dedicado

- El controlador necesita su **propio bus RS-485**: 38400 baudios y una trama cada
  500 ms no pueden compartir un bus Modbus RTU.
- El **módulo EMEC BT ETH puede seguir conectado** (Nimbus / MyEmec sigue
  funcionando), exactamente igual que junto a un USR-TCP232 con
  `ha-usr-modbus-bridge`. El componente nunca transmite mientras el bus está ocupado
  y reintenta una consulta cuya respuesta se ha perdido.

---

## Cableado

```
ESP32 TX  (e.g. GPIO17) ──→ module TXD (DI)
ESP32 RX  (e.g. GPIO16) ←── module RXD (RO)
3.3V                    ──→ module VCC
GND                     ──── module GND
module A (D+)           ──── controller pin 1  (A = RS-485 +)
module B (D-)           ──── controller pin 2  (B = RS-485 −)
```

Notas:
- Si el controlador no responde nunca, lo más probable es que **A/B estén intercambiados** — basta
  con invertir los dos hilos del bus (probarlo no causa daño).
- Con un módulo de dirección automática **no** se define `flow_control_pin` en el
  bloque `uart:`.
- En un cable largo, termine el bus con 120 Ω en cada extremo.

---

## Uso en su YAML de ESPHome

Obtenga el componente directamente de GitHub — no hay nada que copiar a mano:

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

Todas las entidades son opcionales: declare solo las que quiera. Hay un archivo completo, con
todas ellas, en [`example.yaml`](../../example.yaml).

¿Prefiere una copia local en lugar de Git? Coloque `components/emec/` junto a su YAML
y use:

```yaml
external_components:
  - source:
      type: local
      path: components
    components: [emec]
```

---

## Referencia de configuración

### `emec:` (concentrador)

| Opción | Por defecto | Descripción |
|--------|-------------|-------------|
| `uart_id` | — | El identificador del bus `uart:` (debe ser 38400 8N1). |
| `address` | `1` | Dirección de esclavo RS-485 del controlador (1–99). |
| `update_interval` | `10s` | Periodo del ciclo de lectura completo. |
| `heartbeat_interval` | `500ms` | Periodo del mantenimiento de enlace. Déjelo así salvo que sepa lo que hace. |
| `startup_delay` | `2s` | Periodo solo con heartbeat tras el arranque, antes de la primera consulta. |
| `prefix` | `"34"` | Prefijo de la familia de protocolo, 2 caracteres. |
| `ph_filter` | `threshold: 1.0`, `max_outliers: 3` | Filtro de lecturas de pH anómalas, véase [más abajo](#filtro-de-lecturas-anómalas). `threshold: 0` lo desactiva. |
| `redox_filter` | `threshold: 50`, `max_outliers: 3` | Lo mismo para el Redox (umbral en mV). |
| `tau` | `0` | Campo final de la escritura `paramw`. No se puede volver a leer, así que este valor se envía con cada cambio de *código de acceso / retardo de alimentación / prioridad*. |

Se pueden declarar varios controladores (cada uno en su propia UART): dé a cada bloque `emec:`
un `id` y haga referencia a él con `emec_id` en las plataformas.

### Plataformas

Cada plataforma admite `emec_id` más cualquiera de las claves enumeradas en
[Entidades](#entidades); cada clave acepta las opciones estándar de ESPHome de su
tipo de entidad (`name`, `icon`, `filters`, `disabled_by_default`…).

El botón `sync_clock` requiere además `time_id` (cualquier fuente `time:`
de ESPHome).

---

## Entidades

### `sensor`

| Clave | Descripción |
|-------|-------------|
| `ph` | pH en directo |
| `redox` | Redox en directo (mV) |
| `service_hours` | Contador de servicio (h) |
| `service_offset` | Desfase de servicio |
| `valuer_field3`, `valuer_field4` | Campos en bruto, aún sin descifrar, de la respuesta `valuer` |

### `binary_sensor`

| Clave | Descripción |
|-------|-------------|
| `connected` | El controlador responde al ciclo de lectura |
| `alarm_ph_empty` | Depósito de pH- vacío (bit de alarma `a1`) |
| `alarm_chlorine_empty` | Depósito de cloro vacío (`a2`) |
| `alarm_no_flow` | Sin caudal (`a3`) |
| `standby` | En espera (`a8`) |
| `ph_outlier_alarm` | El pH ha permanecido anómalo más tiempo del que tolera el filtro |
| `redox_outlier_alarm` | El Redox ha permanecido anómalo más tiempo del que tolera el filtro |
| `alarm_4` … `alarm_7` | Bits de alarma sin identificar |
| `output_1` … `output_3` | Estados de las salidas |
| `dosing_alarm_ph_enabled`, `dosing_alarm_redox_enabled` | Umbral de la alarma de dosificación > 0 |
| `probe_failure_ph_enabled`, `probe_failure_redox_enabled` | Umbral de fallo de sonda > 0 |

### `number` (todos modificables)

| Clave | Rango | Se escribe con |
|-------|-------|----------------|
| `ph_high_setpoint`, `ph_low_setpoint` | 0,00 – 14,00, paso de 0,05 | `setpnw` |
| `ph_high_dose`, `ph_low_dose` | 0 – 100 % | `setpnw` |
| `ph_waiting_time` | 0 – 99 min | `setpnw` |
| `redox_low_setpoint`, `redox_high_setpoint` | 0 – 999 mV, paso de 5 | `setpnw` |
| `redox_low_dose`, `redox_high_dose` | 0 – 100 % | `setpnw` |
| `redox_waiting_time` | 0 – 99 min | `setpnw` |
| `max_strokes_ph`, `max_strokes_redox` | 1 – 180 P/m | `setskw` |
| `passcode` | 0 – 9999 | `paramw` |
| `feeding_delay` | 0 – 60 min | `paramw` |
| `dosing_alarm_ph_threshold`, `dosing_alarm_redox_threshold` | 0 (desactivado) o ≥ 1 min | `alldow` |
| `probe_failure_ph_threshold`, `probe_failure_redox_threshold` | 0 (desactivado) o 100 – 250 min | `allprw` |
| `flow_time` | 0 – 99 min | `flowsw` |

### `select` (todos modificables)

| Clave | Opciones | Se escribe con |
|-------|----------|----------------|
| `ph_working_mode`, `redox_working_mode` | `PROPORTIONAL` / `ON/OFF` | `setpnw` |
| `priority_mode` | `No priority` / `pH priority` / `Redox priority` | `paramw` |
| `flow_mode` | `Disable` / `Reverse` / `Direct` | `flowsw` |
| `probe_failure_ph_mode`, `probe_failure_redox_mode` | `DOSE` / `STOP` | `allprw` |
| `dosing_alarm_ph_mode`, `dosing_alarm_redox_mode` | `DOSE` / `STOP` | `alldow` |

### `switch`

| Clave | Descripción | Se escribe con |
|-------|-------------|----------------|
| `standby_input_nc` | La entrada digital de espera es N.C. (apagado = N.A.) | `diginw` |
| `ph_level_input_nc` | La entrada de nivel de pH es N.C. | `diginw` |
| `redox_level_input_nc` | La entrada de nivel de Redox es N.C. | `diginw` |

### `button`

| Clave | Descripción | Se escribe con |
|-------|-------------|----------------|
| `reset_alarms` | Borra las alarmas enclavadas y rearma el filtro de lecturas anómalas | `resalw` |
| `sync_clock` | Envía la hora del ESP al controlador (necesita `time_id`) | `clockw` |

---

## Filtro de lecturas anómalas

Una sonda o un cable largo devuelven a veces un valor absurdo durante una o dos
lecturas. Los sensores en directo `ph` y `redox` se filtran respecto a la **última
lectura normal**:

1. una lectura a menos de `threshold` de ella es normal: se publica y pasa a ser
   la nueva referencia (se siguen las derivas lentas);
2. una lectura más alejada se **ignora** (no se publica, el sensor conserva su
   último valor) y se registra un aviso;
3. si las lecturas vuelven a la normalidad en menos de `max_outliers` lecturas, el
   pico simplemente se descarta;
4. si siguen fuera tras `max_outliers` lecturas, la desviación se
   considera real: `ph_outlier_alarm` / `redox_outlier_alarm` pasa a **ON** y
   las lecturas vuelven a publicarse para que se vea el valor real.

La alarma pasa a OFF por sí sola en cuanto el valor vuelve a estar a menos de
`threshold` de la última lectura normal. Si el nuevo nivel es el esperado (sonda
sustituida o calibrada), pulse **Reset alarms**: la lectura actual pasa a ser
la nueva referencia.

Con los valores por defecto (`±1.0` pH, `±50 mV`, `max_outliers: 3`) y un
`update_interval` de 10 s, una desviación tiene que durar 40 s (4 lecturas) para activar la
alarma.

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

El filtro solo actúa sobre lo que se publica: el controlador sigue regulando con
sus propias lecturas.

---

## Notas sobre el protocolo

- Bus: **38400 8N1**, tramas ASCII.
- Heartbeat: `34tb00 #0#\r\n` cada 500 ms aproximadamente.
- Consulta: `3401<cmd>\r\r` — atención al **doble CR**.
- Respuesta de lectura: `34gpd01&WD#f1#f2#…#<cmd>end\r`.
- Escritura: `3401<cmd><payload><cmd>end\r\r`, donde la carga útil son los campos leídos
  concatenados **sin `#`**, cada uno rellenado con ceros hasta su ancho fijo.
- Confirmación de escritura: `34gpd01&<cmd>okend\r`; una trama que contiene `no#` … `end` es un
  rechazo.

```
→ 3401setpntr\r\r
← 34gpd01&WD#0770#0730#040#000#00#0#0630#0670#050#000#00#0#setpntrend\r

→ 3401setpnw0760073004000000006300670050000000setpnwend\r\r
← 34gpd01&setpnwokend\r
```

La disposición de los campos de cada orden está documentada al principio de
[`components/emec/emec_protocol.h`](../../components/emec/emec_protocol.h), que es
C++ puro, sin dependencia de ESPHome.

---

## Solución de problemas

Ajuste `logger: level: DEBUG` para obtener una línea del bus cada 30 s:

```
[emec]: bus: rx 5120 bytes / 233 frames, tx 310 frames, 110 replies, 0 timeouts
```

| Síntoma | Causa probable / solución |
|---------|---------------------------|
| `controller not answering`, `rx 0 bytes` | No se recibe nada: pin RX sin conectar al RO/RXD del módulo, módulo sin alimentación o bus sin conectar. Con un módulo de dirección automática normalmente se ve al menos el eco de las tramas propias. |
| `rx` aumenta pero `0 replies` | **A/B intercambiados** o `address` incorrecta. |
| Lecturas correctas, `write … failed (rejected or no ACK)` | El controlador ha rechazado el valor (por ejemplo, un umbral de fallo de sonda entre 1 y 99) o ha respondido `#no#change`. Compruebe que el valor es uno que acepta el panel frontal. |
| `timeouts` ocasionales | Inofensivo: cada consulta se reintenta y las entidades conservan su último valor. |
| `write refused: … out of range or queue full` | El valor no cabe en el campo, o hay más de 16 escrituras pendientes. |

---

## Pruebas sin el controlador

El núcleo del protocolo tiene pruebas unitarias fuera del dispositivo, contra un controlador simulado:

```bash
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_protocol.cpp -o /tmp/emec_test && /tmp/emec_test
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_filter.cpp -o /tmp/emec_filter && /tmp/emec_filter
```

[`tests/pump_simulator.py`](../../tests/pump_simulator.py) emula un WDPHRH en un
pseudoterminal, lo que permite ejecutar el componente completo en una compilación ESPHome `host:`
(`uart: port: /tmp/emec_pty`):

```bash
python3 tests/pump_simulator.py --link /tmp/emec_pty --values /tmp/emec_values
echo "7.23 655" > /tmp/emec_values   # edit while it runs to inject spikes
```

---

## Créditos

- Protocolo obtenido por ingeniería inversa escuchando la pasarela EMEC BT ETH en el
  bus RS-485 y correlacionando cada campo con la interfaz de Nimbus / MyEmec.
- Proyecto complementario para una pasarela USR-TCP232 + una integración de Home Assistant:
  [ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge).
- El mismo enfoque para las bombas de calor Hayward / Silverline:
  [ha-esphome-hayward](https://github.com/Elwinmage/ha-esphome-hayward).

---

## Licencia

MIT — véase [LICENSE](../../LICENSE).
