# lif-snn — Neurones LIF et réseaux de neurones impulsionnels

Étude du neurone *Leaky Integrate-and-Fire* (LIF) et des réseaux de neurones impulsionnels
(SNN), du circuit en composants discrets jusqu'à l'implémentation sur FPGA, avec trois buts :
**enseignement**, **recherche** et **implémentation matérielle**.

**Auteur :** Steve Beaulieu, ing.
**Publication :** siliconblackbox.ca (à venir)

## Cadre

Le neurone LIF se réduit à un circuit RC à fuite, un seuil et une remise à zéro :

τ · dV/dt = −(V − V_repos) + R · I(t) ; si V ≥ V_seuil : impulsion, V ← V_reset, période réfractaire

Le projet relie trois représentations du même modèle et mesure leurs écarts :

circuit discret (breadboard) ↔ simulation (SPICE et modèle numérique) ↔ FPGA (VHDL)

Chaque comparaison porte sur des grandeurs mesurables : constante de temps τ = RC, seuil,
tension de reset, période réfractaire, courbe fréquence-courant (f-I).

## Méthode de travail

Chaque jalon suit le même cycle : **protocole** (écrit et gelé par commit avant la mesure)
→ **montage** → **mesures** (données brutes immuables + fiche `.meta.yaml` avec SHA-256)
→ **analyse** (scripts reproductibles) → **rapport**. Les valeurs attendues sont calculées
avant la séance de banc. Les décisions sont consignées en ADR datés dans `docs/decisions/`.

## État d'avancement

| Phase | Description | État |
|---|---|---|
| 0 | Fondations : dépôt, gabarits, inventaire du banc, import des résultats FPGA existants (F0.1) | En cours |
| 1 | Modèle de référence : J1.1 simulation Python (mêmes R, C, seuil et période réfractaire que le montage), J1.2 simulation SPICE (LTspice) du circuit réel | À venir |
| 2 | LIF-01 sur breadboard, un étage à la fois : J2.1 intégrateur à fuite (ampli-op, R∥C), J2.2 comparateur à hystérésis, J2.3 remise à zéro et période réfractaire (interrupteur analogique ou MOSFET, 555), J2.4 acquisition de V_m (USB-6210) et des spikes (AD2) | À venir |
| 3 | Banc hybride : stimulus par le générateur Siglent ou l'AD2, courbe f-I et comparaison au modèle | À venir |
| 4 | Entrées numériques : sorties Arduino, ESP32 ou FPGA (Cmod A7) vers le nœud sommateur, résistance = poids synaptique, poids programmables par potentiomètres numériques ; sortie spike vers le FPGA pour horodatage | À venir |
| 5 | Petit réseau discret (2 ou 3 neurones) : excitation, inhibition, inhibition latérale, oscillateur à deux neurones | À venir |
| 6 | FPGA (VHDL, Vivado) : reprise des travaux existants, comparaison au neurone analogique ; plus tard adaptation de fréquence et STDP | À venir |
| 7 | Matériel pédagogique : un labo par jalon des phases 1 à 6 | À venir |

Plan détaillé et justification : [ADR du 2026-12-07](docs/decisions/2026-12-07_plan_neurone_discret.md).

## Organisation du dépôt

```
docs/          Architecture (modèle LIF, SNN), décisions (ADR), procédures, références,
               inventaire du banc (equipement_labo.md)
hardware/      Neurone discret lif-01 : schémas, KiCad, nomenclature, photos, outils
simulation/    SPICE du circuit, modèle LIF numérique, réseaux SNN logiciels
fpga/          VHDL (rtl/), bancs de test (tb/), contraintes, scripts Tcl par carte
experiments/   Un dossier autoportant par jalon (protocole, données, figures, rapport)
software/      Acquisition (SCPI, DAQ), analyse (impulsions, f-I), gabarits
enseignement/  Notes de cours, labos (énoncés et solutions), diapos, démos
journal/       Cahier de laboratoire daté, feuilles de banc
media/         Schémas d'ensemble, photos, vidéos
```

## Licences

| Contenu | Licence |
|---|---|
| Code et HDL (`software/`, `simulation/`, `fpga/`) | [MIT](LICENSE) |
| Documents, matériel pédagogique, rapports, figures, photos et données | [CC BY 4.0](LICENSE-docs.md) |
| Matériel (schémas, PCB dans `hardware/`) | [CERN-OHL-P v2](LICENSE-hardware.md) |

Les documents de tiers cités dans `docs/references/` (fiches techniques, publications)
demeurent la propriété de leurs auteurs respectifs.
