# ha-esphome-emec
> <a href="https://elwinmage.github.io/elwintech/pt/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Faz parte do [**ElwinTech**](https://elwinmage.github.io/elwintech/pt/) — toda a casa no Home Assistant, com a sua vista 3D animada: edifício, água, aquário, manutenção e infraestrutura.

[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-esphome-emec.svg?style=flat-square)](https://github.com/Elwinmage/ha-esphome-emec/commits/main)
[![ESPHome](https://img.shields.io/badge/ESPHome-external%20component-blue.svg?style=flat-square)](https://esphome.io/components/external_components.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Idiomas disponíveis:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

**Componente externo ESPHome para monitorizar e controlar um controlador de piscina
pH / Redox EMEC WDPHRH (bombas doseadoras) por RS-485, nativamente no Home Assistant — sem
cloud, sem gateway, sem Pi.**

O ESP32 fica no barramento RS-485 tal como o gateway EMEC BT ETH (e pode
coexistir com ele). Lê os valores
de pH / Redox em direto, os alarmes e todas as definições, e expõe todos os parâmetros
editáveis (pontos de regulação, percentagens de dosagem, modos de funcionamento, alarmes, caudal, entradas
digitais…) como entidades ESPHome normais.

É o gémeo ESPHome do suporte EMEC do
[ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge): o mesmo
protocolo obtido por engenharia inversa, as mesmas entidades, mas a correr no ESP em vez de
passar por um gateway USR-TCP232 e por uma integração Home Assistant.

> **Estado.** A camada de protocolo é uma adaptação da que corre em produção
> no `ha-usr-modbus-bridge` (v1.4.x). Este componente foi validado contra
> um controlador simulado (teste unitário + compilação ESPHome `host` completa comandada através
> da API nativa), **ainda não num WDPHRH real a partir de um ESP32**. Comece por
> verificar as leituras antes de confiar nas escritas e, por favor, dê notícias.

---

## Índice

- [Como funciona](#como-funciona)
- [Hardware](#hardware)
- [Ligações](#ligações)
- [Utilização no seu YAML ESPHome](#utilização-no-seu-yaml-esphome)
- [Referência de configuração](#referência-de-configuração)
- [Entidades](#entidades)
- [Filtro de leituras anómalas](#filtro-de-leituras-anómalas)
- [Notas sobre o protocolo](#notas-sobre-o-protocolo)
- [Resolução de problemas](#resolução-de-problemas)
- [Testar sem o controlador](#testar-sem-o-controlador)
- [Créditos](#créditos)
- [Licença](#licença)

---

## Como funciona

O WDPHRH fala um **protocolo ASCII da família ERMES**, não Modbus. Neste
barramento **o ESP é o mestre**:

- envia um **heartbeat a cada 500 ms** — sem ele, o controlador deixa de
  responder;
- a cada `update_interval` executa um **ciclo de leitura** dos 11 comandos de leitura
  (`valuer`, `setpntr`, `allrmr`…) e publica o que mudou;
- uma alteração de definição é uma **leitura-modificação-escrita**: o grupo é lido de novo, um
  campo é substituído, o grupo inteiro é reescrito e depois lido outra vez. A
  entidade só mostra o novo valor depois de o controlador o ter confirmado, pelo que
  uma escrita rejeitada nunca deixa um valor errado no Home Assistant.

Os pedidos são sempre enviados logo a seguir a um heartbeat, e nada é transmitido
enquanto o controlador está a falar, pelo que a cadência de 500 ms nunca é perturbada.

Tudo corre localmente no ESP; o Home Assistant só vê entidades ESPHome
normais através da API nativa.

---

## Hardware

- **Qualquer ESP32** (clássico, S2, S3, C3, P4…).
- Um **transcetor RS-485**. **Fortemente recomendado: um módulo de direção automática**,
  por exemplo baseado no **MAX13487E** — tem apenas `VCC / TXD / RXD / GND`
  (sem pino DE/RE) e comuta a direção sozinho.
  - Evite um simples **MAX485** de 5 V comandado por lógica de 3,3 V: a sua saída RO é de 5 V
    (não é segura para a maioria dos pinos do ESP32).
- Alimente o transcetor a **3,3 V** para que a sua linha RO/RXD seja segura para o ESP.

### Um barramento dedicado

- O controlador precisa do seu **próprio barramento RS-485**: 38400 baud e uma trama a cada
  500 ms não podem partilhar um barramento Modbus RTU.
- O **módulo EMEC BT ETH pode continuar ligado** (o Nimbus / MyEmec continua a
  funcionar), exatamente como ao lado de um USR-TCP232 com o
  `ha-usr-modbus-bridge`. O componente nunca transmite enquanto o barramento está ocupado
  e repete um pedido cuja resposta se perdeu.

---

## Ligações

```
ESP32 TX  (e.g. GPIO17) ──→ module TXD (DI)
ESP32 RX  (e.g. GPIO16) ←── module RXD (RO)
3.3V                    ──→ module VCC
GND                     ──── module GND
module A (D+)           ──── controller pin 1  (A = RS-485 +)
module B (D-)           ──── controller pin 2  (B = RS-485 −)
```

Notas:
- Se o controlador nunca responder, o mais provável é que **A/B estejam trocados** — basta
  inverter os dois fios do barramento (experimentar não faz mal).
- Com um módulo de direção automática **não** se define `flow_control_pin` no
  bloco `uart:`.
- Num cabo comprido, termine o barramento com 120 Ω em cada extremidade.

---

## Utilização no seu YAML ESPHome

Obtenha o componente diretamente do GitHub — nada para copiar à mão:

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

Todas as entidades são opcionais: declare apenas as que quiser. Há um ficheiro completo, com
todas elas, em [`example.yaml`](../../example.yaml).

Prefere uma cópia local em vez do Git? Coloque `components/emec/` ao lado do seu YAML
e use:

```yaml
external_components:
  - source:
      type: local
      path: components
    components: [emec]
```

---

## Referência de configuração

### `emec:` (hub)

| Opção | Predefinição | Descrição |
|-------|--------------|-----------|
| `uart_id` | — | O id do barramento `uart:` (tem de ser 38400 8N1). |
| `address` | `1` | Endereço de escravo RS-485 do controlador (1–99). |
| `update_interval` | `10s` | Período do ciclo de leitura completo. |
| `heartbeat_interval` | `500ms` | Período do keepalive. Deixe como está, salvo se souber o que faz. |
| `startup_delay` | `2s` | Período só com heartbeat após o arranque, antes do primeiro pedido. |
| `prefix` | `"34"` | Prefixo da família de protocolo, 2 caracteres. |
| `ph_filter` | `threshold: 1.0`, `max_outliers: 3` | Filtro de leituras de pH anómalas, ver [mais abaixo](#filtro-de-leituras-anómalas). `threshold: 0` desativa-o. |
| `redox_filter` | `threshold: 50`, `max_outliers: 3` | O mesmo para o Redox (limiar em mV). |
| `tau` | `0` | Campo final da escrita `paramw`. Não pode ser lido de volta, pelo que este valor é enviado em cada alteração de *código de acesso / atraso de alimentação / prioridade*. |

Podem ser declarados vários controladores (cada um na sua própria UART): dê a cada bloco `emec:`
um `id` e refira-o com `emec_id` nas plataformas.

### Plataformas

Cada plataforma aceita `emec_id` mais qualquer uma das chaves listadas em
[Entidades](#entidades); cada chave aceita as opções ESPHome normais do seu
tipo de entidade (`name`, `icon`, `filters`, `disabled_by_default`…).

O botão `sync_clock` exige ainda `time_id` (qualquer fonte `time:`
do ESPHome).

---

## Entidades

### `sensor`

| Chave | Descrição |
|-------|-----------|
| `ph` | pH em direto |
| `redox` | Redox em direto (mV) |
| `service_hours` | Contador de serviço (h) |
| `service_offset` | Desvio de serviço |
| `valuer_field3`, `valuer_field4` | Campos em bruto, ainda não compreendidos, da resposta `valuer` |

### `binary_sensor`

| Chave | Descrição |
|-------|-----------|
| `connected` | O controlador responde ao ciclo de leitura |
| `alarm_ph_empty` | Reservatório de pH- vazio (bit de alarme `a1`) |
| `alarm_chlorine_empty` | Reservatório de cloro vazio (`a2`) |
| `alarm_no_flow` | Sem caudal (`a3`) |
| `standby` | Em espera (`a8`) |
| `ph_outlier_alarm` | O pH manteve-se anómalo mais tempo do que o filtro tolera |
| `redox_outlier_alarm` | O Redox manteve-se anómalo mais tempo do que o filtro tolera |
| `alarm_4` … `alarm_7` | Bits de alarme não identificados |
| `output_1` … `output_3` | Estados das saídas |
| `dosing_alarm_ph_enabled`, `dosing_alarm_redox_enabled` | Limiar do alarme de dosagem > 0 |
| `probe_failure_ph_enabled`, `probe_failure_redox_enabled` | Limiar de falha de sonda > 0 |

### `number` (todos editáveis)

| Chave | Intervalo | Escrito por |
|-------|-----------|-------------|
| `ph_high_setpoint`, `ph_low_setpoint` | 0,00 – 14,00, passo de 0,05 | `setpnw` |
| `ph_high_dose`, `ph_low_dose` | 0 – 100 % | `setpnw` |
| `ph_waiting_time` | 0 – 99 min | `setpnw` |
| `redox_low_setpoint`, `redox_high_setpoint` | 0 – 999 mV, passo de 5 | `setpnw` |
| `redox_low_dose`, `redox_high_dose` | 0 – 100 % | `setpnw` |
| `redox_waiting_time` | 0 – 99 min | `setpnw` |
| `max_strokes_ph`, `max_strokes_redox` | 1 – 180 P/m | `setskw` |
| `passcode` | 0 – 9999 | `paramw` |
| `feeding_delay` | 0 – 60 min | `paramw` |
| `dosing_alarm_ph_threshold`, `dosing_alarm_redox_threshold` | 0 (desligado) ou ≥ 1 min | `alldow` |
| `probe_failure_ph_threshold`, `probe_failure_redox_threshold` | 0 (desligado) ou 100 – 250 min | `allprw` |
| `flow_time` | 0 – 99 min | `flowsw` |

### `select` (todos editáveis)

| Chave | Opções | Escrito por |
|-------|--------|-------------|
| `ph_working_mode`, `redox_working_mode` | `PROPORTIONAL` / `ON/OFF` | `setpnw` |
| `priority_mode` | `No priority` / `pH priority` / `Redox priority` | `paramw` |
| `flow_mode` | `Disable` / `Reverse` / `Direct` | `flowsw` |
| `probe_failure_ph_mode`, `probe_failure_redox_mode` | `DOSE` / `STOP` | `allprw` |
| `dosing_alarm_ph_mode`, `dosing_alarm_redox_mode` | `DOSE` / `STOP` | `alldow` |

### `switch`

| Chave | Descrição | Escrito por |
|-------|-----------|-------------|
| `standby_input_nc` | A entrada digital de espera é N.F. (desligado = N.A.) | `diginw` |
| `ph_level_input_nc` | A entrada de nível de pH é N.F. | `diginw` |
| `redox_level_input_nc` | A entrada de nível de Redox é N.F. | `diginw` |

### `button`

| Chave | Descrição | Escrito por |
|-------|-----------|-------------|
| `reset_alarms` | Limpa os alarmes memorizados e rearma o filtro de leituras anómalas | `resalw` |
| `sync_clock` | Envia a hora do ESP para o controlador (precisa de `time_id`) | `clockw` |

---

## Filtro de leituras anómalas

Uma sonda ou um cabo comprido devolvem por vezes um valor absurdo durante uma ou duas
leituras. Os sensores em direto `ph` e `redox` são filtrados em relação à **última
leitura normal**:

1. uma leitura a menos de `threshold` dela é normal: é publicada e passa a ser
   a nova referência (as derivas lentas são acompanhadas);
2. uma leitura mais afastada é **ignorada** (não publicada, o sensor mantém o seu
   último valor) e é registado um aviso;
3. se as leituras voltarem ao normal em menos de `max_outliers` leituras, o
   pico é simplesmente descartado;
4. se continuarem fora ao fim de `max_outliers` leituras, o desvio é
   considerado real: `ph_outlier_alarm` / `redox_outlier_alarm` passa a **ON** e
   as leituras voltam a ser publicadas para que se veja o valor real.

O alarme passa a OFF sozinho assim que o valor volta a ficar a menos de
`threshold` da última leitura normal. Se o novo nível for esperado (sonda
substituída ou calibrada), prima **Reset alarms**: a leitura atual passa a ser
a nova referência.

Com os valores predefinidos (`±1.0` pH, `±50 mV`, `max_outliers: 3`) e um
`update_interval` de 10 s, um desvio tem de durar 40 s (4 leituras) para disparar o
alarme.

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

O filtro só atua sobre o que é publicado: o controlador continua a regular com as
suas próprias leituras.

---

## Notas sobre o protocolo

- Barramento: **38400 8N1**, tramas ASCII.
- Heartbeat: `34tb00 #0#\r\n` a cada 500 ms, aproximadamente.
- Pedido: `3401<cmd>\r\r` — atenção ao **duplo CR**.
- Resposta de leitura: `34gpd01&WD#f1#f2#…#<cmd>end\r`.
- Escrita: `3401<cmd><payload><cmd>end\r\r`, em que a carga útil são os campos lidos
  concatenados **sem `#`**, cada um preenchido com zeros até à sua largura fixa.
- Confirmação de escrita: `34gpd01&<cmd>okend\r`; uma trama que contenha `no#` … `end` é uma
  rejeição.

```
→ 3401setpntr\r\r
← 34gpd01&WD#0770#0730#040#000#00#0#0630#0670#050#000#00#0#setpntrend\r

→ 3401setpnw0760073004000000006300670050000000setpnwend\r\r
← 34gpd01&setpnwokend\r
```

A disposição dos campos de cada comando está documentada no início de
[`components/emec/emec_protocol.h`](../../components/emec/emec_protocol.h), que é
C++ puro, sem dependência do ESPHome.

---

## Resolução de problemas

Defina `logger: level: DEBUG` para obter uma linha do barramento a cada 30 s:

```
[emec]: bus: rx 5120 bytes / 233 frames, tx 310 frames, 110 replies, 0 timeouts
```

| Sintoma | Causa provável / correção |
|---------|---------------------------|
| `controller not answering`, `rx 0 bytes` | Nada é recebido: pino RX não ligado ao RO/RXD do módulo, módulo sem alimentação ou barramento não ligado. Com um módulo de direção automática, normalmente vê-se pelo menos o eco das próprias tramas. |
| `rx` aumenta mas `0 replies` | **A/B trocados** ou `address` errado. |
| Leituras corretas, `write … failed (rejected or no ACK)` | O controlador recusou o valor (por exemplo, um limiar de falha de sonda entre 1 e 99) ou respondeu `#no#change`. Verifique se o valor é aceite pelo painel frontal. |
| `timeouts` ocasionais | Inofensivo: cada pedido é repetido e as entidades mantêm o último valor. |
| `write refused: … out of range or queue full` | O valor não cabe no campo, ou há mais de 16 escritas pendentes. |

---

## Testar sem o controlador

O núcleo do protocolo tem testes unitários fora do dispositivo, contra um controlador simulado:

```bash
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_protocol.cpp -o /tmp/emec_test && /tmp/emec_test
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_filter.cpp -o /tmp/emec_filter && /tmp/emec_filter
```

[`tests/pump_simulator.py`](../../tests/pump_simulator.py) emula um WDPHRH num
pseudoterminal, o que permite correr o componente inteiro numa compilação ESPHome `host:`
(`uart: port: /tmp/emec_pty`):

```bash
python3 tests/pump_simulator.py --link /tmp/emec_pty --values /tmp/emec_values
echo "7.23 655" > /tmp/emec_values   # edit while it runs to inject spikes
```

---

## Créditos

- Protocolo obtido por engenharia inversa, escutando o gateway EMEC BT ETH no
  barramento RS-485 e correlacionando cada campo com a interface Nimbus / MyEmec.
- Projeto complementar para um gateway USR-TCP232 + uma integração Home Assistant:
  [ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge).
- A mesma abordagem para as bombas de calor Hayward / Silverline:
  [ha-esphome-hayward](https://github.com/Elwinmage/ha-esphome-hayward).

---

## Licença

MIT — ver [LICENSE](../../LICENSE).
