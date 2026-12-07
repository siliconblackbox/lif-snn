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
| 1 | LIF-01 sur breadboard, un étage à la fois : L1.1 intégrateur à fuite, L1.2 comparateur de seuil, L1.3 remise à zéro et période réfractaire, L1.4 courbe f-I et comparaison au modèle | À venir |
| 2 | Simulations : SPICE du circuit, modèle numérique, écarts au banc | À venir |
| 3 | Deux neurones couplés (synapse discrète), puis petit réseau | À venir |
| 4 | FPGA (VHDL, Vivado) : reprise des travaux existants, comparaison au neurone analogique | À venir |
| 5 | Matériel pédagogique : labos et démos tirés des phases 1 à 4 | À venir |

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
