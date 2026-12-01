# ha-esphome-emec
> <a href="https://elwinmage.github.io/elwintech/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Fait partie d'[**ElwinTech**](https://elwinmage.github.io/elwintech/) — toute la maison dans Home Assistant, avec sa vue 3D animée : bâtiment, eau, aquarium, entretien et infrastructure.

[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-esphome-emec.svg?style=flat-square)](https://github.com/Elwinmage/ha-esphome-emec/commits/main)
[![ESPHome](https://img.shields.io/badge/ESPHome-external%20component-blue.svg?style=flat-square)](https://esphome.io/components/external_components.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Langues disponibles :**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

**Composant externe ESPHome pour surveiller et piloter un régulateur de piscine
pH / Redox EMEC WDPHRH (pompes doseuses) en RS-485, nativement dans Home Assistant — sans
cloud, sans passerelle, sans Pi.**

L'ESP32 prend place sur le bus RS-485 comme le fait la passerelle EMEC BT ETH (et peut
cohabiter avec elle). Il lit les valeurs
pH / Redox en direct, les alarmes et tous les réglages, et expose tous les paramètres
modifiables (consignes, pourcentages de dosage, modes de fonctionnement, alarmes, débit, entrées
numériques…) sous forme d'entités ESPHome standard.

C'est le jumeau ESPHome de la prise en charge EMEC de
[ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge) : même
protocole obtenu par rétro-ingénierie, mêmes entités, mais exécuté sur l'ESP au lieu de
passer par une passerelle USR-TCP232 et une intégration Home Assistant.

> **État.** La couche protocole est un portage de celle qui tourne en production
> dans `ha-usr-modbus-bridge` (v1.4.x). Ce composant a été validé contre
> un régulateur simulé (test unitaire + compilation ESPHome `host` complète pilotée par
> l'API native), **pas encore sur un vrai WDPHRH depuis un ESP32**. Commencer par
> vérifier les lectures avant de se fier aux écritures, et merci de faire un retour.

---

## Sommaire

- [Fonctionnement](#fonctionnement)
- [Matériel](#matériel)
- [Câblage](#câblage)
- [Utilisation dans votre YAML ESPHome](#utilisation-dans-votre-yaml-esphome)
- [Référence de configuration](#référence-de-configuration)
- [Entités](#entités)
- [Filtre des mesures anormales](#filtre-des-mesures-anormales)
- [Notes sur le protocole](#notes-sur-le-protocole)
- [Dépannage](#dépannage)
- [Tester sans le régulateur](#tester-sans-le-régulateur)
- [Remerciements](#remerciements)
- [Licence](#licence)

---

## Fonctionnement

Le WDPHRH parle un **protocole ASCII de la famille ERMES**, pas du Modbus. Sur
ce bus, **l'ESP est le maître** :

- il envoie un **heartbeat toutes les 500 ms** — sans lui, le régulateur cesse de
  répondre ;
- à chaque `update_interval`, il déroule un **cycle de lecture** des 11 commandes de lecture
  (`valuer`, `setpntr`, `allrmr`…) et publie ce qui a changé ;
- un changement de réglage est une **lecture-modification-écriture** : le groupe est relu, un
  champ est remplacé, le groupe entier est réécrit, puis relu. L'entité
  n'affiche la nouvelle valeur qu'une fois acquittée par le régulateur ; ainsi,
  une écriture refusée ne laisse jamais une valeur fausse dans Home Assistant.

Les requêtes partent toujours juste après un heartbeat, et rien n'est émis
pendant que le régulateur parle : la cadence de 500 ms n'est donc jamais perturbée.

Tout tourne localement sur l'ESP ; Home Assistant ne voit que des entités ESPHome
standard à travers l'API native.

---

## Matériel

- **N'importe quel ESP32** (classique, S2, S3, C3, P4…).
- Un **émetteur-récepteur RS-485**. **Fortement recommandé : un module à direction automatique**,
  par exemple à base de **MAX13487E** — il n'a que `VCC / TXD / RXD / GND`
  (pas de broche DE/RE) et bascule de sens tout seul.
  - Éviter un simple **MAX485** 5 V piloté par une logique 3,3 V : sa sortie RO est en 5 V
    (dangereux pour la plupart des broches d'ESP32).
- Alimenter l'émetteur-récepteur en **3,3 V** pour que sa ligne RO/RXD soit sans danger pour l'ESP.

### Un bus dédié

- Le régulateur a besoin de son **propre bus RS-485** : 38400 bauds et une trame toutes les
  500 ms ne peuvent pas partager un bus Modbus RTU.
- Le **module EMEC BT ETH peut rester branché** (Nimbus / MyEmec continue de
  fonctionner), exactement comme à côté d'un USR-TCP232 avec
  `ha-usr-modbus-bridge`. Le composant n'émet jamais quand le bus est occupé
  et renvoie une requête dont la réponse s'est perdue.

---

## Câblage

```
ESP32 TX  (e.g. GPIO17) ──→ module TXD (DI)
ESP32 RX  (e.g. GPIO16) ←── module RXD (RO)
3.3V                    ──→ module VCC
GND                     ──── module GND
module A (D+)           ──── controller pin 1  (A = RS-485 +)
module B (D-)           ──── controller pin 2  (B = RS-485 −)
```

Remarques :
- Si le régulateur ne répond jamais, **A et B sont très probablement inversés** — il suffit
  d'intervertir les deux fils du bus (essai sans risque).
- Avec un module à direction automatique, on ne définit **pas** `flow_control_pin` dans le
  bloc `uart:`.
- Sur un câble long, terminer le bus par 120 Ω à chaque extrémité.

---

## Utilisation dans votre YAML ESPHome

Récupérer le composant directement depuis GitHub — rien à copier à la main :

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

Chaque entité est facultative : ne déclarer que celles qui sont voulues. Un fichier complet, avec
toutes les entités, se trouve dans [`example.yaml`](../../example.yaml).

Une copie locale plutôt que Git ? Déposer `components/emec/` à côté de votre YAML
et utiliser :

```yaml
external_components:
  - source:
      type: local
      path: components
    components: [emec]
```

---

## Référence de configuration

### `emec:` (concentrateur)

| Option | Défaut | Description |
|--------|--------|-------------|
| `uart_id` | — | L'identifiant du bus `uart:` (obligatoirement en 38400 8N1). |
| `address` | `1` | Adresse esclave RS-485 du régulateur (1–99). |
| `update_interval` | `10s` | Période du cycle de lecture complet. |
| `heartbeat_interval` | `500ms` | Période du maintien de liaison. À laisser tel quel, sauf bonne raison. |
| `startup_delay` | `2s` | Période de heartbeat seul après le démarrage, avant la première requête. |
| `prefix` | `"34"` | Préfixe de la famille de protocole, 2 caractères. |
| `ph_filter` | `threshold: 1.0`, `max_outliers: 3` | Filtre des mesures de pH anormales, voir [plus bas](#filtre-des-mesures-anormales). `threshold: 0` le désactive. |
| `redox_filter` | `threshold: 50`, `max_outliers: 3` | Idem pour le Redox (seuil en mV). |
| `tau` | `0` | Champ final de l'écriture `paramw`. Il ne peut pas être relu ; cette valeur est donc envoyée à chaque changement de *code d'accès / délai d'alimentation / priorité*. |

Plusieurs régulateurs (chacun sur son propre UART) peuvent être déclarés : donner à chaque bloc `emec:`
un `id` et y faire référence par `emec_id` dans les plateformes.

### Plateformes

Chaque plateforme prend `emec_id` plus n'importe lesquelles des clés listées dans
[Entités](#entités) ; chaque clé accepte les options ESPHome standard de son
type d'entité (`name`, `icon`, `filters`, `disabled_by_default`…).

Le bouton `sync_clock` exige en plus `time_id` (n'importe quelle source `time:`
d'ESPHome).

---

## Entités

### `sensor`

| Clé | Description |
|-----|-------------|
| `ph` | pH en direct |
| `redox` | Redox en direct (mV) |
| `service_hours` | Compteur de service (h) |
| `service_offset` | Décalage de service |
| `valuer_field3`, `valuer_field4` | Champs bruts, pas encore compris, de la réponse `valuer` |

### `binary_sensor`

| Clé | Description |
|-----|-------------|
| `connected` | Le régulateur répond au cycle de lecture |
| `alarm_ph_empty` | Bidon de pH- vide (bit d'alarme `a1`) |
| `alarm_chlorine_empty` | Bidon de chlore vide (`a2`) |
| `alarm_no_flow` | Absence de débit (`a3`) |
| `standby` | Veille (`a8`) |
| `ph_outlier_alarm` | Le pH est resté anormal plus longtemps que le filtre ne le tolère |
| `redox_outlier_alarm` | Le Redox est resté anormal plus longtemps que le filtre ne le tolère |
| `alarm_4` … `alarm_7` | Bits d'alarme non identifiés |
| `output_1` … `output_3` | États des sorties |
| `dosing_alarm_ph_enabled`, `dosing_alarm_redox_enabled` | Seuil de l'alarme de dosage > 0 |
| `probe_failure_ph_enabled`, `probe_failure_redox_enabled` | Seuil de défaut de sonde > 0 |

### `number` (tous modifiables)

| Clé | Plage | Écrit par |
|-----|-------|-----------|
| `ph_high_setpoint`, `ph_low_setpoint` | 0,00 – 14,00, pas de 0,05 | `setpnw` |
| `ph_high_dose`, `ph_low_dose` | 0 – 100 % | `setpnw` |
| `ph_waiting_time` | 0 – 99 min | `setpnw` |
| `redox_low_setpoint`, `redox_high_setpoint` | 0 – 999 mV, pas de 5 | `setpnw` |
| `redox_low_dose`, `redox_high_dose` | 0 – 100 % | `setpnw` |
| `redox_waiting_time` | 0 – 99 min | `setpnw` |
| `max_strokes_ph`, `max_strokes_redox` | 1 – 180 P/m | `setskw` |
| `passcode` | 0 – 9999 | `paramw` |
| `feeding_delay` | 0 – 60 min | `paramw` |
| `dosing_alarm_ph_threshold`, `dosing_alarm_redox_threshold` | 0 (désactivé) ou ≥ 1 min | `alldow` |
| `probe_failure_ph_threshold`, `probe_failure_redox_threshold` | 0 (désactivé) ou 100 – 250 min | `allprw` |
| `flow_time` | 0 – 99 min | `flowsw` |

### `select` (tous modifiables)

| Clé | Options | Écrit par |
|-----|---------|-----------|
| `ph_working_mode`, `redox_working_mode` | `PROPORTIONAL` / `ON/OFF` | `setpnw` |
| `priority_mode` | `No priority` / `pH priority` / `Redox priority` | `paramw` |
| `flow_mode` | `Disable` / `Reverse` / `Direct` | `flowsw` |
| `probe_failure_ph_mode`, `probe_failure_redox_mode` | `DOSE` / `STOP` | `allprw` |
| `dosing_alarm_ph_mode`, `dosing_alarm_redox_mode` | `DOSE` / `STOP` | `alldow` |

### `switch`

| Clé | Description | Écrit par |
|-----|-------------|-----------|
| `standby_input_nc` | L'entrée numérique de veille est N.F. (éteint = N.O.) | `diginw` |
| `ph_level_input_nc` | L'entrée de niveau pH est N.F. | `diginw` |
| `redox_level_input_nc` | L'entrée de niveau Redox est N.F. | `diginw` |

### `button`

| Clé | Description | Écrit par |
|-----|-------------|-----------|
| `reset_alarms` | Efface les alarmes mémorisées et réarme le filtre des mesures anormales | `resalw` |
| `sync_clock` | Envoie l'heure de l'ESP au régulateur (nécessite `time_id`) | `clockw` |

---

## Filtre des mesures anormales

Une sonde ou un câble long renvoie parfois une valeur absurde pendant une ou deux
mesures. Les capteurs en direct `ph` et `redox` sont filtrés par rapport à la **dernière
mesure normale** :

1. une mesure à moins de `threshold` de celle-ci est normale : elle est publiée et devient
   la nouvelle référence (les dérives lentes sont suivies) ;
2. une mesure plus éloignée est **ignorée** (non publiée, le capteur garde sa
   dernière valeur) et un avertissement est journalisé ;
3. si les mesures redeviennent normales en moins de `max_outliers` mesures, le
   pic est simplement abandonné ;
4. si elles sont toujours hors plage après `max_outliers` mesures, l'écart est
   considéré comme réel : `ph_outlier_alarm` / `redox_outlier_alarm` passe à **ON** et
   les mesures sont de nouveau publiées pour que la vraie valeur soit visible.

L'alarme repasse à OFF d'elle-même dès que la valeur revient à moins de
`threshold` de la dernière mesure normale. Si le nouveau niveau est attendu (sonde
remplacée ou étalonnée), appuyer sur **Reset alarms** : la mesure courante devient
la nouvelle référence.

Avec les valeurs par défaut (`±1.0` pH, `±50 mV`, `max_outliers: 3`) et un
`update_interval` de 10 s, un écart doit durer 40 s (4 mesures) pour déclencher
l'alarme.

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

Le filtre n'agit que sur ce qui est publié : le régulateur continue de réguler sur
ses propres mesures.

---

## Notes sur le protocole

- Bus : **38400 8N1**, trames ASCII.
- Heartbeat : `34tb00 #0#\r\n` toutes les 500 ms environ.
- Requête : `3401<cmd>\r\r` — noter le **double CR**.
- Réponse de lecture : `34gpd01&WD#f1#f2#…#<cmd>end\r`.
- Écriture : `3401<cmd><payload><cmd>end\r\r`, où la charge utile est la suite des champs lus
  concaténés **sans `#`**, chacun complété par des zéros jusqu'à sa largeur fixe.
- Acquittement d'écriture : `34gpd01&<cmd>okend\r` ; une trame contenant `no#` … `end` est un
  refus.

```
→ 3401setpntr\r\r
← 34gpd01&WD#0770#0730#040#000#00#0#0630#0670#050#000#00#0#setpntrend\r

→ 3401setpnw0760073004000000006300670050000000setpnwend\r\r
← 34gpd01&setpnwokend\r
```

La disposition des champs de chaque commande est documentée en tête de
[`components/emec/emec_protocol.h`](../../components/emec/emec_protocol.h), qui est
du C++ pur, sans dépendance à ESPHome.

---

## Dépannage

Régler `logger: level: DEBUG` pour obtenir une ligne sur le bus toutes les 30 s :

```
[emec]: bus: rx 5120 bytes / 233 frames, tx 310 frames, 110 replies, 0 timeouts
```

| Symptôme | Cause probable / correction |
|----------|-----------------------------|
| `controller not answering`, `rx 0 bytes` | Rien n'est reçu : broche RX non reliée au RO/RXD du module, module non alimenté ou bus non raccordé. Avec un module à direction automatique, on voit normalement au moins l'écho de ses propres trames. |
| `rx` augmente mais `0 replies` | **A/B inversés** ou mauvaise `address`. |
| Lectures correctes, `write … failed (rejected or no ACK)` | Le régulateur a refusé la valeur (par exemple un seuil de défaut de sonde entre 1 et 99) ou a répondu `#no#change`. Vérifier que la valeur est acceptée par la façade. |
| `timeouts` occasionnels | Sans gravité : chaque requête est renvoyée, et les entités gardent leur dernière valeur. |
| `write refused: … out of range or queue full` | La valeur ne tient pas dans le champ, ou plus de 16 écritures sont en attente. |

---

## Tester sans le régulateur

Le cœur du protocole est testé unitairement hors cible contre un régulateur simulé :

```bash
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_protocol.cpp -o /tmp/emec_test && /tmp/emec_test
g++ -std=c++17 -Wall -Wextra -I components/emec tests/test_filter.cpp -o /tmp/emec_filter && /tmp/emec_filter
```

[`tests/pump_simulator.py`](../../tests/pump_simulator.py) émule un WDPHRH sur un
pseudo-terminal, ce qui permet de faire tourner tout le composant dans une compilation ESPHome `host:`
(`uart: port: /tmp/emec_pty`) :

```bash
python3 tests/pump_simulator.py --link /tmp/emec_pty --values /tmp/emec_values
echo "7.23 655" > /tmp/emec_values   # edit while it runs to inject spikes
```

---

## Remerciements

- Protocole obtenu par rétro-ingénierie en écoutant la passerelle EMEC BT ETH sur le
  bus RS-485 et en rapprochant chaque champ de l'interface Nimbus / MyEmec.
- Projet compagnon pour une passerelle USR-TCP232 + une intégration Home Assistant :
  [ha-usr-modbus-bridge](https://github.com/Elwinmage/ha-usr-modbus-bridge).
- Même approche pour les pompes à chaleur Hayward / Silverline :
  [ha-esphome-hayward](https://github.com/Elwinmage/ha-esphome-hayward).

---

## Licence

MIT — voir [LICENSE](../../LICENSE).
