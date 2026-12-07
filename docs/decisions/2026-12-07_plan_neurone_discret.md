# ADR 2026-12-07 — Plan de la partie neurone discret

**Statut :** accepté (Steve Beaulieu, 2026-12-07)

## Décision

La partie neurone discret, exploratoire, suit cet ordre. Les numéros entre parenthèses
sont ceux de la liste d'étapes initiale de Steve.

| Phase README | Étape | Contenu | Livrable principal |
|---|---|---|---|
| 1 | J1.1 (1) | Simulation Python du neurone LIF, construite comme **modèle de référence du circuit** : mêmes R, C, seuil, tension de reset et période réfractaire que le montage, pour prédire les mesures | Script dans `simulation/modeles/`, courbes V_m(t) et f-I prédites |
| 1 | J1.2 (1b, ajout) | Simulation SPICE (LTspice) du circuit réel, pont entre l'équation et la breadboard | Fichiers dans `simulation/spice/` |
| 2 | J2.1 à J2.4 (2) | Neurone LIF-01 en pièces discrètes, un étage à la fois : intégrateur à fuite (ampli-op, R∥C en rétroaction), comparateur à hystérésis, remise à zéro (interrupteur analogique ou MOSFET sur C), 555 monostable pour la période réfractaire et l'impulsion de sortie | Montage `hardware/lif-01/`, V_m acquise à la USB-6210, spikes à l'AD2 |
| 3 | J3.x (4) | Banc hybride : le générateur Siglent SDG1032X (mode burst) ou l'AD2 injecte des trains et des formes connus ; courbe f-I mesurée et comparée à f = 1 / (t_ref + τ · ln(R·I / (R·I − V_th))) | Rapport de caractérisation du neurone |
| 4 | J4.x (5) | Entrées numériques : sorties 3,3 V d'Arduino, d'ESP32 ou de FPGA (Cmod A7 de préférence) vers le nœud sommateur, chacune par une résistance qui **est le poids synaptique** ; poids programmables par potentiomètres numériques (Steve en possède) pilotés par le FPGA ; sortie spike vers une entrée FPGA pour l'horodatage | Banc neurone discret ↔ FPGA |
| 5 | J5.x (3) | Petit réseau discret de 2 ou 3 neurones : sortie spike → R (poids) → intégrateur suivant, inhibition par un étage inverseur ; démos d'inhibition latérale et d'oscillateur à deux neurones | Réseau sur breadboard |

Pistes notées pour plus tard : adaptation de fréquence, STDP côté FPGA (phase 6).
Chaque étape doit pouvoir devenir un labo (phase 7).

## Remplace

Le tableau des phases provisoire de `proposition_arborescence_lif-snn.md` (v1.0) et du README
initial (phase 1 = breadboard, phase 2 = simulations, phase 3 = réseau).

## Justification

- **Simulation d'abord, et calée sur le circuit** : elle fournit les valeurs attendues
  avant chaque séance de banc (convention du projet). La première simulation exploratoire
  (τ ≈ 5 ms, seuil 1,75 mV, entrées impulsionnelles) est en millivolts ; en matériel, viser
  des volts (seuil de 1 à 3 V) pour la marge au bruit et au décalage des ampli-op.
- **SPICE ajouté** : il capte ce que l'équation ignore (saturation, offset, charge
  injectée par l'interrupteur de reset, temps de réponse du comparateur).
- **Hybride avant réseau** : un seul neurone bien caractérisé avec des stimulus connus
  et reproductibles, avant de le dupliquer. Un réseau de neurones mal caractérisés ne
  permet pas d'interpréter ce qu'on observe.
- **Entrées MCU/FPGA** : la résistance comme poids est simple, lisible pour les étudiants,
  et la Cmod A7 donne un timing précis et beaucoup de broches. Le lien inverse (spike vers
  FPGA) prépare la phase FPGA. Précautions : masse commune, niveaux 3,3 V, limitation du
  courant injecté.
- **Instruments** : avec τ de 5 à 20 ms, la USB-6210 (16 bits) suffit pour V_m ; l'AD2
  (14 bits, 100 MS/s, analyseur logique 16 canaux) est mieux adapté aux fronts des spikes
  et aux trains multiples. Voir `docs/equipement_labo.md`.

## Références

- Discussion du projet, 2026-12-07 (liste d'étapes de Steve, avis, accord).
- `docs/equipement_labo.md` — inventaire du banc.
- Gerstner, W., Kistler, W. M., Naud, R., Paninski, L. (2014). *Neuronal Dynamics*, ch. 1.
