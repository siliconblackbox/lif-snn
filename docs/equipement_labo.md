# Équipement de laboratoire — Projet lif-snn

Document vivant. Dernière mise à jour : 2026-12-07 (ajout des potentiomètres numériques, détail USB-6001 et myDAQ).
Rôle : inventaire des instruments, de leur connectivité et de leur usage prévu dans le projet (neurone LIF discret sur breadboard, réseaux SNN, implémentation FPGA en VHDL).
Les adresses utilisées par les scripts sont dans `software/acquisition/instruments.yaml`.
Source : inventaire du projet Conscience globale (2026-12-06), recentré sur lif-snn.

## 1. Instruments de banc Siglent (réseau local, SCPI)

| Instrument | Modèle | Caractéristiques clés | Interface | Adresse IP | Usage prévu dans le projet |
|---|---|---|---|---|---|
| Oscilloscope | SDS1104X-E | 4 canaux, 100 MHz, 1 GSa/s, 14 Mpts, ADC 8 bits, FFT intégrée, Bode avec générateur Siglent | LAN / USB, SCPI | 192.168.1.50 | Visualisation simultanée de l'entrée, du potentiel de membrane V(t), de la sortie du comparateur et du reset ; mesure de la fréquence de décharge (courbe f-I), de la période réfractaire et des constantes de temps (montée/décharge RC) ; captures d'écran pour labos et rapports |
| Multimètre | SDM3045X | 4½ chiffres (60 000 points) | LAN / USB, SCPI | 192.168.1.51 | Mesure du courant d'entrée injecté (µA), du seuil du comparateur, de la tension de reset et des points de repos ; vérification des valeurs R et C (τ = RC) |
| Générateur de fonctions | SDG1032X | 2 canaux, 30 MHz, 150 MSa/s, 14 bits, arbitraire | LAN / USB, SCPI | 192.168.1.52 | Stimulus du neurone : échelons et rampes de courant (via convertisseur V-I), trains d'impulsions (entrées synaptiques), formes arbitraires ; balayage automatisé pour la courbe f-I ; horloge ou stimulus de test pour les cartes FPGA |
| Alimentation | SPD3303X-E | 2 × 30 V / 3 A + sortie fixe (2,5 / 3,3 / 5 V), résolution 10 mV / 10 mA | LAN / USB, SCPI | 192.168.1.53 | Alimentation symétrique ±V des ampli-op et comparateurs, 5 V pour le 555 et la logique ; balayages de tension contrôlés par script (courant d'entrée DC) ; journalisation V/I |

### Identification (`*IDN?`, 2026-11-22, tous joignables en VXI-11 `TCPIP::<ip>::INSTR`)

| Instrument | Numéro de série | Firmware | Latence `*IDN?` |
|---|---|---|---|
| SDS1104X-E | SDSMMFCD5R9811 | 8.1.6.1.37R2 | 8 ms |
| SDM3045X | SDM34FBX5R1459 | 5.01.01.06R1 | 23 ms |
| SDG1032X | SDG1XCBD5R5645 | 1.01.01.33R1B6 | 13 ms |
| SPD3303X-E | SPD3XIED5R8322 | 1.01.01.02.07R2 (matériel V3.0) | 9 ms |

Trace d'origine : projet Conscience globale, `software/acquisition/logs/idn_20261122-230239.yaml`. À refaire dans lif-snn au premier lancement de `idn_check.py`.

Notes :
- La résolution de 10 mA de la SPD3303X-E ne permet pas de mesurer le courant d'entrée du neurone (ordre du µA) → le courant se mesure au SDM3045X ou via une résistance de shunt.
- L'ADC 8 bits du SDS1104X-E suffit pour repérer les décharges et mesurer les temps ; pour comparer finement V(t) au modèle (ajustement de τ, seuil, reset), utiliser l'AD2 (14 bits) ou la USB-6210 (16 bits).
- Bruit du SPD3303X-E mesuré : ≈ 75 µV eff. (0–5 kHz), négligeable devant les tensions de membrane visées.

## 2. Acquisition (DAQ)

| Instrument | Caractéristiques clés | Interface logicielle | Usage prévu |
|---|---|---|---|
| Digilent Analog Discovery 2 NI Edition (SN 210321A298CE) | Oscilloscope 2 canaux 14 bits / 100 MS/s, AWG 2 canaux, analyseur de réseau (Bode), analyseur de spectre, analyseur logique 16 canaux, alim ±5 V | WaveForms + SDK Python (`dwf`) | Banc portable pour les labos (stimulus + mesure de V(t) sur un seul appareil) ; captures 14 bits pour ajuster le modèle LIF ; analyseur logique pour les trains d'impulsions (sorties de plusieurs neurones, sorties FPGA) |
| NI USB-6210 (`Dev1`, SN 013271B1) | 16 entrées analogiques, 16 bits, 250 kS/s (agrégé) ; étalonnage externe 2008-01-15 (échu) ; caractérisée (conforme) | NI-DAQmx, Python `nidaqmx` | Acquisitions multicanal de plusieurs neurones discrets (petit réseau) ; enregistrements longs pour statistiques des intervalles entre décharges (ISI) |
| Phidget InterfaceKit 1018 (SN 317239, firmware 904) + sonde de température 1124 | 8 entrées analogiques ratiométriques | Phidget22 | Température ambiante (covariable : dérive des fuites et du seuil) |
| NI USB-6001 | 8 entrées analogiques (4 en différentiel), 14 bits, 20 kS/s (agrégé) ; **2 sorties analogiques** 14 bits, ±10 V, 5 kS/s par voie, ≈ 5 mA ; 13 E/S numériques ; 1 compteur 32 bits | NI-DAQmx, Python `nidaqmx` | Appoint : stimulus lent I(t) (rampes, échelons) ; journalisation lente ; E/S numériques pour commander un reset ou compter les spikes |
| NI myDAQ | 2 entrées analogiques différentielles, 16 bits, 200 kS/s par voie, ±10 V ou ±2 V ; **2 sorties analogiques** 16 bits, ±10 V, jusqu'à 200 kS/s (courant de sortie faible, ≈ 2 mA) ; 8 E/S numériques ; multimètre intégré ; alimentations +5 V et ±15 V (≈ 500 mW au total) | NI-DAQmx, Python `nidaqmx` | **La plus adaptée pour injecter I(t)** sous script (AO vers convertisseur V-I) tout en mesurant V_m et la sortie spike ; peut alimenter un petit montage (±15 V pour les ampli-op) ; labos étudiants |

Notes :
- La USB-6210 n'a **aucune sortie analogique** : pour un stimulus I(t) piloté par script avec acquisition synchrone, utiliser la myDAQ (16 bits, 200 kS/s), la USB-6001 (5 kS/s, suffisant pour des rampes lentes) ou l'AD2. Les sorties AO débitent peu de courant : passer par un convertisseur tension-courant ou une résistance série vers le nœud sommateur.
- Spécifications de la USB-6001 et de la myDAQ : valeurs de référence du fabricant, à confirmer avec les fiches techniques (`docs/references/datasheets/`).

## 3. Poste d'acquisition et infrastructure

- **daq-win11** : VM 220 sur pve-bureau (ThinkPad, Proxmox), Windows 11 Pro, IP 192.168.1.16, bureau à distance (utilisateur `.\steve`). NI-DAQmx, WaveForms, Phidget22, Git, Google Drive pour ordinateur. Environnement conda propre à lif-snn : à créer (actuellement `rng`, Python 3.12, conda-forge).
- Transmission USB **par port** depuis le concentrateur de pve-bureau : `3-9.2` = USB-6210, `3-9.3` = AD2, `3-9.4` = Phidget 1018 ; `3-9.1.x` = 4 Cmod A7 vers la VM `fpga-lab`.
- Dépôt de travail : portable `D:\Projets\lif-snn` (code, docs, labos). Clone sur daq-win11 : à décider.
- Données brutes volumineuses : hors Git (Google Drive puis Zenodo), avec `.meta.yaml` + SHA-256 par fichier.

## 4. Cartes FPGA (VHDL, Vivado ; Quartus au besoin)

| Carte | Famille | Usage possible dans le projet |
|---|---|---|
| Cmod A7-35T (×4) | Xilinx Artix-7 | Cible principale : neurone LIF numérique (virgule fixe), petits réseaux SNN ; compatible breadboard, donc interfaçable avec le neurone discret ; 4 cartes pour réseaux répartis |
| Nexys 4 | Xilinx Artix-7 | Labos (boutons, interrupteurs, afficheurs, VGA pour visualiser l'activité) ; réseaux plus grands |
| Kria KV260 | Xilinx Zynq UltraScale+ | Réseaux SNN de grande taille, accélération avec ARM + logique programmable |
| Ultra96-V2 | Xilinx Zynq UltraScale+ | Appoint (ARM + FPGA) |
| DE0-Nano | Intel Cyclone IV E | Portage Altera au besoin ; compatible breadboard |
| DE10-Nano | Intel Cyclone V SoC (ARM + FPGA) | Portage Altera ; réseau SNN avec contrôle sous Linux |
| DE0-CV | Intel Cyclone V | Appoint / labos Altera |
| Cyclone II Starter Kit | Intel Cyclone II | Ancien — appoint |
| Cyclone IV GX Transceiver Starter Kit | Intel Cyclone IV GX | Appoint |
| Virtex-II Pro | Xilinx (legacy) | Non prévu |

## 5. Potentiomètres numériques (poids synaptiques)

Usage : poids synaptiques programmables (phase 4 et suivantes, voir `docs/decisions/2026-12-07_plan_neurone_discret.md`), pilotés en SPI par le FPGA (Cmod A7) ou un microcontrôleur.

| Circuit | Qté | Caractéristiques clés | Boîtier | Usage prévu |
|---|---|---|---|---|
| Microchip MCP42010 | 5 | Double 10 kΩ, 256 pas, SPI, chaînable par la broche SO ; alimentation unique 2,7–5,5 V, bornes limitées à 0–VDD ; courant de curseur ≈ 1 mA max | DIP-14 | Synapses excitatrices |
| Analog Devices AD5262BRUZ20 | 2 | Double 20 kΩ, 256 pas, SPI ; alimentation double ±5 V possible | TSSOP-16 (adaptateur DIP) | Synapses inhibitrices ou bipolaires |
| Analog Devices AD5262BRUZ50 | 2 | Double 50 kΩ, 256 pas, SPI ; alimentation double ±5 V possible | TSSOP-16 (adaptateur DIP) | Synapses inhibitrices ou bipolaires |

Total : 18 poids programmables (10 × 10 kΩ, 4 × 20 kΩ, 4 × 50 kΩ).

Notes :
- Montage prévu des MCP42010 : en diviseur de tension, spike sur la borne A, B à la masse, curseur puis résistance fixe vers le nœud sommateur. Le poids est alors linéaire en code (D/256), et le courant de curseur reste sous la limite.
- Les MCP42010 n'acceptent que des tensions entre 0 et VDD : pas de signal négatif sur leurs bornes. Pour l'inhibition, passer par un étage inverseur ou utiliser les AD5262 sous ±5 V.
- Vérifier le brochage et les limites dans les fiches techniques (`docs/references/datasheets/`) avant le montage.

## 6. Plateformes numériques d'appoint

- Raspberry Pi 3B (×2), Arduino UNO Q (×2), W5500-EVB-Pico / Pico2, ESP32 (2 × Freenove, 2 × Arduino Nano ESP32), Arduino Portenta H7 : orchestration de banc, génération de trains d'impulsions, neurone LIF logiciel de référence en temps réel.
- Carte Waveshare High-Precision AD/DA (ADS1256 24 bits + DAC8532) pour Raspberry Pi : stimulus analogique programmable (courant d'entrée) et mesure lente — appoint.

## 7. Pile logicielle de contrôle des instruments

- `pyvisa` + `pyvisa-py` (pas besoin de NI-VISA pour le LAN) — ressources `TCPIP::<ip>::INSTR` ou socket brut `TCPIP::<ip>::5025::SOCKET`
- `nidaqmx` pour les DAQ NI ; SDK WaveForms (`dwf`) pour l'AD2 ; `Phidget22`
- Scripts : `software/acquisition/` — `instruments.yaml` ; à reprendre ou adapter de Conscience globale : `instruments.py`, `idn_check.py` ; à écrire : balayage f-I, mesure de τ.

## 8. À compléter

- [ ] Composants et outillage pour le neurone discret (ampli-op, comparateurs, 555, transistors, R/C de précision)
- [ ] Versions de Vivado / Quartus installées et VM `fpga-lab`
- [ ] Adresses IP des UNO Q
- [ ] Dates d'étalonnage, s'il y a lieu
