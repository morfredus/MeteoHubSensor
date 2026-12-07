# MeteoHubSensor

[![Version](https://img.shields.io/badge/version-0.34.1-blue.svg)](VERSION)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Platform: ESP32-S3](https://img.shields.io/badge/Platform-ESP32--S3-orange.svg)](https://www.espressif.com/)

> 🇬🇧 English version: [README.md](README.md)

Sonde météo extérieure autonome, en liaison **ESP-NOW** avec la station **MeteoHub**. Carte cible : **ESP32-S3 Super Mini** (LED RGB, sans écran).

---

## 1. Responsabilité du projet

**MeteoHubSensor** a une responsabilité unique : **mesurer l'environnement extérieur et transmettre ses métriques brutes par ESP-NOW**.

Ce nœud n'est **pas une nouvelle brique de morfSystem**. Pas de serveur web, pas d'historique local.

### Rôles :
- **Super Mini (Outdoor)** : *"Je mesure, je clignote le statut, je transmets."*
- **MeteoHub** : *"Je reçois, je valide, je stocke, j'affiche et j'expose."*

---

## 2. Architecture ESP-NOW

```
              ┌─────────────────┐
              │  ESP32-S3       │
              │  MeteoHub       │
              └────────┬────────┘
                       │ ESP-NOW
              ┌────────▼────────┐
              │  Super Mini     │
              │  LED RGB        │
              │  AHT20 / BMP280 │
              └────────┬────────┘
                       │
              ┌────────┴────────┐
              ▼                 ▼
        Température         Humidité
```

### Changer de hub : appairage par appui long sur BOOT

La sonde parle à **un seul** MeteoHub, en unicast. La MAC de ce hub est
mémorisée dans la NVS de la sonde : pas besoin de la connaître à la compilation,
ni de reflasher pour changer de hub.

1. Ne laisser allumé, à portée radio, **que** le MeteoHub à associer
   (MeteoHub **≥ 1.46.0**).
2. Sonde en marche, maintenir **BOOT environ 3 s**, jusqu'à ce que la LED passe
   au **bleu fixe**, puis **relâcher** : l'appairage démarre au relâchement.
   Un appui de plus de 10 s est ignoré (bouton considéré comme coincé). Ne pas
   maintenir BOOT en branchant la sonde : c'est le mode de flashage de l'ESP32.
3. La sonde balaie les canaux 1 à 13 en demandant « qui est hub ? ». Le hub
   répond avec son identité et sa MAC ; la sonde confirme en unicast et attend
   l'accusé de réception du hub.
4. **3 éclairs verts** : appairée, la nouvelle MAC est en NVS, les mesures
   repartent en unicast vers ce hub. **3 éclairs rouges** : échec, l'ancienne
   association est **conservée telle quelle**.

Règles :

- **Volontaire uniquement.** Un hub éteint ou hors de portée ne déclenche jamais
  de changement de récepteur : la sonde garde ses mesures en attente et
  continue de viser son hub.
- **Un échec n'efface rien.** Tant qu'un nouveau hub n'a pas répondu ET accusé la
  confirmation, la sonde garde l'ancienne MAC (en NVS comme en mémoire).
- **Plusieurs hubs à portée.** Si deux hubs différents répondent pendant le
  balayage, la sonde refuse (éclairs rouges) plutôt que de choisir au hasard.
  Une fois l'appairage fait, les autres hubs peuvent être rallumés : la sonde
  retrouve le canal de SON hub par le BSSID exact de son point d'accès
  « MH-NOW », et non plus par le premier « MH-NOW » venu.
- **Pas de doublon, pas de trou.** La confirmation porte le dernier numéro de
  mesure accusé par l'ancien hub : le nouveau hub reprend de là et ne reçoit
  que les mesures encore en attente.
- **Bouton coincé = aucun effet.** Un appui permanent (boîtier qui presse le
  bouton, humidité sur GPIO0) ne se relâche jamais : il ne lance pas
  d'appairage, et le réveil par bouton n'est même pas armé tant que GPIO0 reste
  bas. Les mesures continuent normalement.
- Recherche bornée à **60 s**. Un appui court est ignoré.
- Le hub (≥ 1.47.0) **n'archive plus que la sonde qui l'a choisi** : une sonde
  d'établi allumée à côté ne peut plus mélanger ses mesures à celles de dehors. L'appui réveille la
  sonde de son sommeil ; elle se rendort ensuite pour le temps restant, sans
  décaler la cadence des mesures.

Sans appairage enregistré (sonde neuve, flash effacée), la sonde **n'envoie
rien** : `ESPNOW_RECEIVER_MAC` (`include/config.h`) est à zéro depuis la 0.25.0.
Elle garde ses mesures en attente et ne scanne plus de canal tant qu'un appui
long sur BOOT ne l'a pas appairée. Une MAC en dur aurait visé un hub précis, et
après un échange de hubs (prod ↔ banc de test) une sonde effacée aurait envoyé
ses mesures au mauvais hub.

### Buffer local : aucune mesure perdue, sans vider l'accu

Chaque mesure est écrite en Flash **avant** d'être envoyée, puis gardée jusqu'à
ce que le hub en accuse réception. Si le hub est éteint ou hors de portée, la
sonde renvoie ensuite ce qui manque, dans l'ordre, au plus 10 mesures par
réveil. Rétention : 30 jours de mesures en attente.

Depuis la 0.24.0, ce buffer est un **journal en segments** : un petit fichier
par jour de mesures (`/mhs/<seq>.seg`), écrit uniquement par ajout. Le
filigrane d'accusé vit en NVS, et un segment entièrement accusé est supprimé.
L'ancien buffer, un seul fichier de 276 Ko, était recopié en entier par
LittleFS à chaque mesure : 4,5 s mesurées, radio allumée. Au premier
démarrage en 0.24.0, les mesures encore en attente de l'ancien fichier sont
reprises, puis il est effacé.

---

## 3. Matériel

Le brochage vit dans `include/board_config.h`, sélectionné par le define
`SENSOR_BOARD_S3` posé par l'environnement PlatformIO.

**ESP32-S3 Super Mini** (env `sonde-supermini`)
- 4 Mo flash + 2 Mo PSRAM quad (inutilisée), USB CDC natif. **Pas d'écran** (statut par LED).
- Statut = LED RGB GPIO 48 (bleu acquisition, vert OK, rouge erreur).
- **I2C** : SDA = GP8, SCL = GP9. Batterie : Li-ion, module régulateur 3,3 V, pont 100k/100k sur GP4.
- ESP-NOW plafonné à **11 dBm** (contrainte matérielle validée par test : pleine puissance = pas d'ACK).
- **Capteurs** : DHT22 sur GP1 (référence température et humidité, sans repli), BMP280 (pression seule ; l'AHT20 du module n'est plus lu). Réserve anémomètre sur GP5.
- Détail : [`docs/cablage.md`](docs/cablage.md).

---

## 4. LED RGB

- **Bleu** : boot et acquisition.
- **Vert** : livraison confirmée (le hub a accusé réception, ACK unicast).
- **Rouge** : non livré (pas d'ACK du hub).
- **Bleu fixe** (après ~3 s d'appui sur BOOT) : appairage en cours.
- **3 éclairs verts / rouges** : appairage réussi / échoué (association inchangée).

---

## 5. Compilation et flash

1. Copier `include/secrets_example.h` vers `include/secrets.h` **dans ce projet**.

```bash
# ESP32-S3 Super Mini
pio run -e sonde-supermini
pio run -e sonde-supermini -t upload
pio run -e sonde-supermini -t monitor
```

Si le port série n'apparaît pas : tenir BOOT, tap RESET, relâcher BOOT.

---

## 6. Auteur & Licence

Développé par **morfredus** pour la station météo **MeteoHub**.  
Licence : **GPL v3**.

## Intégration continue

Des workflows GitHub Actions vivent dans `.github/workflows/` (générés par le script morfTools
`gen-ci-workflows.py`) :

- **`ci.yml`** : à chaque push sur une branche (donc au merge vers `main`), sur un tag `v*` dont
  le commit n'a pas encore de run réussi, et sur les pull requests de forks, compile et lance les tests sous
  PlatformIO (le firmware, plus les tests natifs s'il y en a). Les changements de documentation seule l'ignorent et un run périmé est annulé
  par un commit plus récent.
