# LIF-01 — Neurone LIF en pièces discrètes (breadboard)

**Statut :** v0.5, choix validés par Steve le 2026-12-08 (v0.2 : reset par CD4053 ; v0.3 : LM393 ; v0.4 : TL074 ; v0.5 : spike court de 100 µs séparé de t_ref, seuil réglable de 1 à 3 V, sortie 3,3 V)
**Auteur :** Steve Beaulieu, ing.
**Jalon :** phase 2, J2.0 à J2.5 (voir `docs/decisions/2026-12-07_plan_neurone_discret.md`)
**Licence :** CERN-OHL-P v2 (matériel), CC BY 4.0 (texte)

Les valeurs ci-dessous sont **calculées**, pas encore mesurées. Les brochages sont ceux des boîtiers DIP-8 / DIP-16 usuels : à vérifier dans les fiches techniques (`docs/references/datasheets/`) avant de câbler.

---

## 1. Principe et chaîne de blocs

```
V_in ──R_in──┬──[A1 intégrateur à fuite R_f∥C_f]──(−V_m)──[A2 inverseur ×(−1)]── V_m
             │            ▲                                                      │
             │            │ S1 (CD4053) + R_s : court-circuite C_f                ▼
             │            │                              LM393-1 (seuil réglable + hystérésis)
             │   U3 555 « réfractaire » (RST, t_ref = 2 ms) ◄──┐    ▲ V_w (P_th tamponné par A3)
             │                                                  ├── différentiateur ◄── CMP
             │   U5 555 « spike » (SPK, 100 µs, 0/5 V) ◄───────┘
             │            └──► LM393-2 ──► SPK33 (0/3,3 V, collecteur ouvert) → Cmod A7 / AD2
           nœud sommateur (masse virtuelle) : autres entrées / poids plus tard
```

| Bloc | Composant | Rôle |
|---|---|---|
| A1 | ¼ TL074 | Intégrateur inverseur à fuite : C_f = membrane, R_f = fuite |
| A2 | ¼ TL074 | Inverseur de gain −1 : rend V_m positif pour des entrées positives (3,3 V MCU/FPGA en phase 4) |
| A3 | ¼ TL074 | Suiveur : tampon de la tension de consigne du seuil V_w (multitour P_th) |
| U2 | LM393 | Moitié 1 : comparateur à hystérésis, seuil réglable de ≈ 1,1 à 3,0 V (nominal 2,02 V). Moitié 2 : translation de SPK vers 3,3 V |
| U3 | NE555 | Monostable « réfractaire » : t_ref ≈ 2 ms, commande `RST` du reset |
| U5 | NE555 | Monostable « spike » : impulsion de sortie `SPK` de 100 µs, 0/5 V |
| U4 | CD4053B | Multiplexeur analogique CMOS (un canal utilisé comme interrupteur, fermé quand A = 1) en parallèle sur C_f : remise à zéro pendant t_ref |

Choix de l'inverseur A2 : sans lui, une entrée positive donne une sortie d'intégrateur négative ; il faudrait un seuil négatif et un reset sur un nœud à tension négative. A2 garde tout en logique « positive », ce qui simplifie la phase 4 (entrées 3,3 V).

## 2. Équations et valeurs calculées

### 2.1 Membrane (A1 + A2)

Le nœud sommateur est une masse virtuelle : le courant d'entrée vaut I = V_in / R_in, indépendamment de V_m.

  τ · dV_m/dt = −V_m + R_f · I        avec τ = R_f · C_f

| Paramètre | Valeur | Commentaire |
|---|---|---|
| R_f | 100 kΩ 1 % | Fuite |
| C_f | 100 nF film (MKT/PP), 5 % | Membrane ; **mesurer** la valeur réelle (SDM3045X en capacimètre) |
| τ | **10 ms** | f_c = 1/(2πτ) = 15,9 Hz |
| R_in | 100 kΩ 1 % | R_in = R_f ⇒ gain DC = 1 : V_m∞ = V_in (lecture directe R_f·I = V_in) |
| Courant | I = V_in / 100 kΩ = 10 µA/V | |

Pour τ = 5 ms ou 20 ms : C_f = 47 nF ou 220 nF (τ ≈ 4,7 ou 22 ms), sans toucher au reste.

**Choix de l'ampli-op : TL074** (quadruple, entrées JFET, en stock ×3). Erreurs attendues : décalage ≈ 3 mV typ. (10 mV max) × (1 + R_f/R_in) = 6 mV typ. (20 mV max) sur V_m, soit < 1 % du seuil ; courant de polarisation de l'ordre de 30 pA (I_B · R_f ≈ 3 µV), sans effet sur la fuite. Aucune résistance de compensation n'est nécessaire. L'ampli C (A3) tamponne la consigne du seuil (§2.2). L'ampli D reste libre (suiveur à la masse), pour une 2ᵉ entrée tamponnée ou un 2ᵉ neurone.

**Repli (bipolaire) : NE5532 ou LM358.** I_B = 200 nA typ. (NE5532) décalerait V_m de I_B · R_f = 20 mV (1 % de la rhéobase). Il faut alors R_c = R_in∥R_f ≈ 47 kΩ, découplée par 100 nF, entre IN+ de A1 et la masse : il reste I_os · R_f + 2 · V_os ≈ 2 mV typ., < 25 mV au pire.

### 2.2 Seuil à hystérésis (LM393)

LM393 alimenté entre +12 V (VCC) et la masse (GND) : la plage de mode commun va de 0 à VCC − 1,5 = 10,5 V, ce qui couvre V_m même sans décharge. Une seule moitié est utilisée, et le LM339 convient de la même façon. V_m arrive sur l'entrée inverseuse (broche 2, par R_i = 10 kΩ, qui limite le courant si V_m descend sous −0,3 V), la référence sur l'entrée non inverseuse (broche 3). Quand V_m dépasse le seuil, la sortie passe à 0 (front actif bas, ce que veut le déclencheur du 555).

Rappel R_p = 2,2 kΩ vers +5 V (2,3 mA, sous le courant de puits garanti de 6 mA du LM393 ; R_p ≪ R_h, donc négligeable pour les seuils). Temps de réponse ≈ 1,3 µs, négligeable.

**Seuil réglable et borné.** Diviseur depuis +5 V : R_a = 10 kΩ (haut), multitour P_th = 10 kΩ, R_b = 5,1 kΩ (bas), soit 25,1 kΩ et 0,2 mA. Le curseur donne V_w de 1,02 V à 3,01 V. A3 (suiveur TL074) tamponne V_w, puis R_x = 20 kΩ va vers `REF`, et R_h = 1 MΩ relie la sortie à `REF`. Grâce au tampon, l'hystérésis ne dépend pas de la position du curseur.

  Sortie haute (5 V) : V_TH+ = V_w · R_h/(R_h + R_x) + 5 · R_x/(R_h + R_x) = 0,980 · V_w + 0,098 V
  Sortie basse (0 V) : V_TL = 0,980 · V_w
  Hystérésis ΔV = 5 · R_x/(R_h + R_x) ≈ **98 mV**, constante

| V_w (V) | V_TH+ (V) | V_TL (V) |
|---|---|---|
| 1,02 (butée basse) | 1,10 | 1,00 |
| **1,965 (nominal)** | **2,024** | **1,926** |
| 3,01 (butée haute) | 3,05 | 2,95 |

Le seuil effectif du modèle est V_TH+. L'hystérésis évite les déclenchements multiples quand V_m approche lentement le seuil (courant juste au-dessus de la rhéobase), où quelques mV de bruit suffisent. Les seuils sont proportionnels au +5 V : mesurer le +5 V, V_w et V_TH+ au multimètre et utiliser les valeurs mesurées dans le modèle. Le réglage numérique (potentiomètre numérique ou DAC) viendra plus tard.

### 2.3 Période réfractaire (U3) et spike (U5) : deux monostables NE555

Les deux monostables sont déclenchés **en parallèle** par la même impulsion du différentiateur (C_d = 1 nF, R_t = 10 kΩ vers +5 V, D1 = 1N4148 vers +5 V). Celle-ci dure ≈ 10 µs à chaque front descendant du comparateur, donc moins que les deux largeurs d'impulsion : pas d'allongement.

- **U3, réfractaire :** t_ref = 1,1 · R_T · C_T = 1,1 × 18 kΩ × 100 nF = **1,98 ms**, d'où f_max = 1/t_ref ≈ 505 Hz. La sortie `RST` commande le CD4053B.
- **U5, spike :** t_spk = 1,1 · R_S · C_S = 1,1 × 9,1 kΩ × 10 nF = **100 µs**. La sortie `SPK` (0/5 V) est le spike du neurone.

Comme V_m est maintenu à 0 pendant t_ref, le comparateur ne peut pas redéclencher : les spikes respectent aussi la période réfractaire, et leur largeur fixe ne dépend plus de t_ref.

**Charge synaptique (phases 4 et 5).** Un spike envoyé par R_syn vers le nœud sommateur d'un neurone suivant apporte Q = (V_SPK / R_syn) · t_spk. Avec R_syn = 100 kΩ, Q = 50 µA × 100 µs = 5 nC, soit ΔV_m = Q / C_f = **50 mV**, ou 2,5 % du seuil (≈ 40 spikes coïncidents pour atteindre le seuil depuis le repos). Le niveau haut du NE555 bipolaire dépend de la charge : R_pu2 = 4,7 kΩ vers +5 V le ramène près de 5 V. Il faudra mesurer V_SPK, ou le tamponner plus tard, car Q lui est proportionnelle.

**Variante :** le CD4047 du kit (monostable CMOS, sortie rail à rail, t ≈ 2,48 · R · C) peut remplacer U5.

**Sortie 3,3 V `SPK33` (Cmod A7, AD2).** La 2ᵉ moitié du LM393 sert de translateur : SPK sur IN2+, 2,5 V (diviseur 10 k / 10 k depuis +5 V) sur IN2−. La sortie à collecteur ouvert est rappelée par R_pu33 = 2,2 kΩ **au 3,3 V du récepteur** (broche 3V3 de la Cmod A7, ou V+ de l'AD2 réglée à 3,3 V). Le niveau est exact, sans risque de surtension, et sans alimentation à rétro-alimenter si le récepteur est éteint. Le retard est de ≈ 1 µs. L'inventaire ne contient pas de 74LVC en DIP. En repli, un diviseur 1 kΩ / 2 kΩ sur `SPK` donne ≈ 3,3 V si SPK = 5 V.

### 2.4 Remise à zéro (CD4053B + R_s)

Alimentation du CD4053B : **VDD = +5 V, VSS = 0 V, VEE = −12 V** (VDD − VEE = 17 V, sous le maximum recommandé de 18 V ; maximum absolu 20 V).
- La commande (A, B, C, INH) est référencée à VSS–VDD : elle accepte directement une logique 0/5 V. V_IH = 3,5 V min à VDD = 5 V.
- Les bornes analogiques acceptent VEE à VDD, soit −12 V à +5 V : elles couvrent `M_N` (0 à −2 V en fonctionnement, −10,5 V en saturation du TL074) et `SUM` (0 V).
- R_on ≈ 125 Ω typique (jusqu'à ≈ 240 Ω) à 15–17 V entre VDD et VEE ; il varie peu sur 0 à −2 V.

Pendant t_ref, le canal `a` court-circuite C_f à travers R_s = 220 Ω (valeur conservée) :
- courant de crête ≈ V_th / (R_s + R_on) ≈ 2 V / 345 Ω ≈ 6 mA, sous la limite de ±10 mA du CD4053B ;
- constante de décharge (R_s + R_on) · C_f ≈ 35 µs (46 µs au pire), V_m < 1 % de V_th en ≈ 160 à 210 µs ≪ t_ref ;
- V_m reste maintenu à ≈ 0 V pendant tout t_ref : le modèle « reset à 0 puis réfractaire bloqué » est respecté ;
- l'injection de charge, de l'ordre de quelques pC sur 100 nF, donne < 0,1 mV ;
- fuite à l'état ouvert : typiquement de l'ordre du pA, garantie ±100 nA max à 25 °C, soit au pire 0,5 % du courant de rhéobase (20 µA) ; à vérifier en J2.4.

**Option de précision : ADG513** (en stock ×2, DIP-16). R_on = 30 Ω typ., fuite ±0,1 nA max, commande TTL (V_INH = 2,4 V, donc pas de R_pu). Mais il est spécifié seulement en ±5 V (VDD − VSS ≤ 44 V en maximum absolu) : il faudrait un −5 V (ICL7660 en stock) et accepter que `M_N` ne descende pas sous −5 V, ce qui interdit le test J2.1 à V_in > 5 V sans précautions. Le CD4053B reste le choix de base ; l'ADG513 est une piste si la fuite mesurée en J2.4 est gênante.

**Précautions propres au CD4053B :**
1. **Niveau de commande :** la sortie haute d'un NE555 bipolaire peut descendre à ≈ VCC − 1,7 V (≈ 3,3 V), sous le V_IH de 3,5 V. Il faut donc soit une résistance de rappel R_pu = 4,7 kΩ entre `RST` et +5 V (la sortie monte alors à ≈ 5 V à vide), soit un TLC555 / LMC555 (CMOS, sortie rail à rail).
2. **Bornes analogiques dans [VEE, VDD] :** si V_in devient négatif, `M_N` monte vers +10 V, au-dessus de VDD. Les diodes de protection internes du CD4053 conduisent alors, avec un risque de verrouillage (latch-up). Parade : **D2 = 1N4148 entre `M_N` (anode) et `SUM` (cathode)**, en parallèle sur C_f. Elle écrête `M_N` à ≈ +0,6 V, donc V_m ≥ −0,6 V. En fonctionnement normal, D2 est polarisée en inverse sous ≤ 2 V et sa fuite (nA) est négligeable devant 20 µA. Il faut éviter une diode Schottky, dont la fuite de l'ordre du µA fausserait la fuite membranaire.
3. **Mise sous tension :** activer les trois voies de la SPD ensemble (ALL ON) avant d'appliquer V_in, pour qu'aucun signal ne précède VDD/VEE.
4. **Phase 5 (inhibition) :** D2 empêche V_m de descendre sous ≈ −0,6 V. Pour une hyperpolarisation plus profonde, il faudra revoir l'alimentation (p. ex. VDD = +6 V, VEE = −12 V) ou l'interrupteur.

### 2.5 Courbe f-I théorique

Avec V_reset = 0 et R_f · I = V_in (car R_in = R_f) :

  f = 1 / ( t_ref + τ · ln( V_in / (V_in − V_th) ) ),  pour V_in > V_th ; f = 0 sinon.

Rhéobase : V_in = V_th ≈ 2,02 V, soit I_rh ≈ 20 µA. Valeurs prédites (τ = 10 ms, t_ref = 1,98 ms, V_th = 2,024 V) :

| V_in (V) | I (µA) | f prédite (Hz) |
|---|---|---|
| 2,1 | 21 | 28,4 |
| 2,25 | 22,5 | 40,1 |
| 2,5 | 25 | 53,9 |
| 3 | 30 | 75,7 |
| 3,5 | 35 | 94,2 |
| 4 | 40 | 110,7 |
| 5 | 50 | 139,5 |
| 6 | 60 | 164,1 |
| 8 | 80 | 204,2 |
| 10 | 100 | 235,8 |

Ces valeurs serviront de référence au script Python (J1.1) une fois R_f, C_f, V_th et t_ref mesurés.

### 2.6 Correspondance avec un neurone biologique (ordres de grandeur)

Le temps est à l'échelle 1:1 ; les tensions et courants sont remis à l'échelle.

| Grandeur | Neurone cortical typique | LIF-01 | Commentaire |
|---|---|---|---|
| Constante de membrane τ | 10 à 30 ms (≈ 20 ms, pyramidal) | 10 ms | Plausible |
| Seuil au-dessus du repos | ≈ 15 à 20 mV (−70 → −55 mV) | 2 V | Échelle ≈ ×100 à ×130 |
| Reset | ≈ −70 à −75 mV (sous le repos, post-hyperpolarisation) | 0 V (= repos) | Simplification du LIF |
| Réfractaire absolue | ≈ 1 à 2 ms | 2 ms | Plausible ; la réfractaire relative (≈ 3 à 10 ms) n'est pas modélisée |
| Durée du potentiel d'action | ≈ 1 ms (0,3 à 0,5 ms pour les interneurones rapides) | 100 µs | Plus court : dans le LIF, le spike est un événement, et sa durée ne sert qu'à transporter la charge synaptique |
| Fréquence de décharge | ≈ 1 à 100 Hz usuel, quelques centaines de Hz au maximum | 0 à ≈ 500 Hz (28 à 236 Hz pour V_in = 2,1 à 10 V) | Plausible |
| Rhéobase | ≈ 50 à 500 pA | 20 µA | Échelle de courant arbitraire |
| PPSE unitaire / seuil | ≈ 0,2 à 1 mV sur 15 mV (1 à 7 %) | 50 mV sur 2 V (2,5 %) avec R_syn = 100 kΩ | Plausible |
| Durée du courant synaptique | ≈ 1 à 5 ms (AMPA) | 100 µs (quasi-impulsion de Dirac) | Une synapse à constante de temps (filtre RC) est une extension possible |

## 3. Alimentations

| Rail | Source | Limite de courant | Alimente |
|---|---|---|---|
| +12 V / −12 V | SPD3303X-E, CH1 + CH2 en mode série (point milieu = masse) | 50 mA par voie | TL074 (V+ / V−), LM393 (VCC = +12 V, GND = 0) ; −12 V aussi sur VEE du CD4053B |
| +5 V | SPD3303X-E, CH3 (sortie fixe 5 V) | — | U3 et U5 (NE555), rappels R_p, R_pu, R_pu2, diviseurs de seuil et de translation, VDD du CD4053B |
| 3,3 V | Récepteur (Cmod A7 3V3 ou AD2 V+) | — | Rappel R_pu33 de `SPK33` seulement |

- Masse unique en étoile sur la breadboard ; relier les masses de toutes les voies et des instruments.
- Découplage : 100 nF céramique au plus près de chaque CI (entre chaque broche d'alimentation et la masse) ; 10 µF électrolytique par rail à l'entrée de la breadboard.
- Consommation attendue : < 15 mA sur ±12 V, < 20 mA sur +5 V (deux NE555) (la résolution de 10 mA de la SPD ne permet pas mieux que de vérifier l'ordre de grandeur).
- Séquence : alimenter ±12 V et +5 V ensemble (ALL ON) avant d'appliquer V_in ; ne jamais appliquer de signal sur le CD4053B hors de [VEE, VDD] = [−12 V, +5 V].
- Option portable (labos) : myDAQ ±15 V + 5 V, mais puissance limitée (≈ 500 mW au total) ; à valider plus tard.

## 4. Schéma détaillé (liste des connexions)

Nœuds : `VIN`, `SUM` (nœud sommateur), `M_N` (sortie A1 = −V_m), `VM`, `VW` (consigne de seuil tamponnée), `REF`, `CMP`, `TRIG`, `RST` (réfractaire), `SPK` (spike 5 V), `SPK33` (spike 3,3 V), `P33` (3,3 V du récepteur), `XS` (point milieu R_s / CD4053B), `P12`, `N12`, `P5`, `0`.

### U1 — TL074 (DIP-14)
| Broche | Signal | Connexion |
|---|---|---|
| 1 | OUT1 (A1) | `M_N` |
| 2 | IN1− | `SUM` |
| 3 | IN1+ | `0` |
| 4 | V+ | `P12` |
| 5 | IN2+ (A2) | `0` |
| 6 | IN2− | nœud R3/R4 |
| 7 | OUT2 (A2) | `VM` |
| 8, 9 | OUT3, IN3− (A3) | reliées : `VW` |
| 10 | IN3+ (A3) | curseur de P_th |
| 11 | V− | `N12` |
| 12 | IN4+ | `0` |
| 13, 14 | IN4−, OUT4 | reliées (suiveur, ampli libre) |

Attention : sur le TL074, V+ est en broche 4 et V− en broche 11 (l'inverse de l'habitude des DIP-8).

### U2 — LM393 (DIP-8)
| Broche | Signal | Connexion |
|---|---|---|
| 1 | OUT1 (collecteur ouvert) | `CMP` |
| 2 | IN1− | `VM` par R_i = 10 kΩ |
| 3 | IN1+ | `REF` |
| 4 | GND | `0` |
| 5 | IN2+ | `SPK` |
| 6 | IN2− | 2,5 V (diviseur 10 kΩ / 10 kΩ entre `P5` et `0`) |
| 7 | OUT2 (collecteur ouvert) | `SPK33`, rappel R_pu33 = 2,2 kΩ vers `P33` |
| 8 | VCC | `P12` |

### U3 — NE555 (DIP-8), monostable réfractaire
| Broche | Signal | Connexion |
|---|---|---|
| 1 | GND | `0` |
| 2 | TRIG | `TRIG` |
| 3 | OUT | `RST` |
| 4 | RESET | `P5` |
| 5 | CTRL | 10 nF vers `0` |
| 6, 7 | THR, DIS | reliées ensemble : R_T vers `P5`, C_T vers `0` |
| 8 | VCC | `P5` |

### U5 — NE555 (DIP-8), monostable spike
| Broche | Signal | Connexion |
|---|---|---|
| 1 | GND | `0` |
| 2 | TRIG | `TRIG` (même nœud que U3.2) |
| 3 | OUT | `SPK` |
| 4 | RESET | `P5` |
| 5 | CTRL | 10 nF vers `0` |
| 6, 7 | THR, DIS | reliées ensemble : R_S vers `P5`, C_S vers `0` |
| 8 | VCC | `P5` |

### U4 — CD4053B (DIP-16), un seul canal utilisé
| Broche | Signal | Connexion |
|---|---|---|
| 11 | A (commande canal a) | `RST` |
| 14 | a (commun) | `M_N` |
| 13 | ay (fermé sur `a` quand A = 1) | `XS` |
| 12 | ax (fermé sur `a` quand A = 0) | non connectée |
| 6 | INH | `0` (actif haut : doit être à 0) |
| 7 | VEE | `N12` |
| 8 | VSS | `0` |
| 16 | VDD | `P5` |
| 10, 9 | B, C | `0` |
| 1, 2, 3, 4, 5, 15 | canaux b et c | non connectées (ou à `0`) |

### Passifs
| Réf. | Valeur | Entre |
|---|---|---|
| R_in | 100 kΩ 1 % | `VIN` – `SUM` |
| R_f | 100 kΩ 1 % | `SUM` – `M_N` |
| C_f | 100 nF film | `SUM` – `M_N` |
| R_s | 220 Ω | `SUM` – `XS` |
| R3 | 10 kΩ 1 % | `M_N` – U1.6 |
| R4 | 10 kΩ 1 % | U1.6 – `VM` |
| R_a | 10 kΩ 1 % | `P5` – P_th (haut) |
| P_th | 10 kΩ multitour | entre R_a et R_b ; curseur → U1.10 |
| R_b | 5,1 kΩ 1 % | P_th (bas) – `0` |
| R_x | 20 kΩ 1 % | `VW` – `REF` |
| R_h | 1 MΩ | `CMP` – `REF` |
| R_p | 2,2 kΩ | `P5` – `CMP` |
| R_i | 10 kΩ | `VM` – U2.2 |
| C_d | 1 nF | `CMP` – `TRIG` |
| R_t | 10 kΩ | `P5` – `TRIG` |
| D1 | 1N4148 | anode `TRIG`, cathode `P5` |
| D2 | 1N4148 | anode `M_N`, cathode `SUM` (protection du CD4053B, écrêtage V_m ≥ −0,6 V) |
| R_pu | 4,7 kΩ | `RST` – `P5` (niveau haut ≥ 3,5 V pour le CD4053B) |
| R_pu2 | 4,7 kΩ | `SPK` – `P5` (niveau haut ≈ 5 V) |
| R_S | 9,1 kΩ 1 % | `P5` – U5.6/7 |
| C_S | 10 nF film ou C0G | U5.6/7 – `0` |
| R_d1, R_d2 | 10 kΩ | diviseur 2,5 V : `P5` – U2.6 – `0` |
| R_pu33 | 2,2 kΩ | `SPK33` – `P33` |
| R_T | 18 kΩ 1 % | `P5` – U3.6/7 |
| C_T | 100 nF film | U3.6/7 – `0` |
| R_o1 | 1 kΩ | sortie de mesure en série : `VM` → TP3 (protection des entrées d'instruments) |
| R_in2 (option) | 100 kΩ | 2ᵉ entrée → `SUM` (trains d'impulsions, phase 3) |

### Netlist (forme SPICE, pour J1.2)

Modèles à associer dans LTspice (TL074, LM393, NE555, interrupteur commandé à la place du CD4053B). Netlist de connexions, non simulée à ce stade.

```spice
* LIF-01 v0.5 — neurone LIF discret
VP12 P12 0 12
VN12 N12 0 -12
VP5  P5  0 5
VSTIM VIN 0 PULSE(0 3 10m 1u 1u 400m 800m)   ; échelon 0 -> 3 V
Rin  VIN SUM 100k
Rf   SUM M_N 100k
Cf   SUM M_N 100n
Rs   SUM XS  220
S1   XS  M_N RST 0 SWRESET                    ; modèle simplifié du CD4053B (canal a)
.model SWRESET SW(Ron=125 Roff=1G Vt=2.5 Vh=0.5)
D2   M_N SUM 1N4148                           ; écrêtage / protection CD4053B
Rpu  RST P5  4.7k
XU1A 0 SUM P12 N12 M_N TL074                  ; IN+ IN- V+ V- OUT (ordre du modèle à vérifier)
R3   M_N INV 10k
R4   INV VM  10k
XU1B 0 INV P12 N12 VM TL074
Ra   P5  PH  10k
RPa  PH  VWI 5k                              ; multitour P_th à mi-course (V_w ≈ 2,0 V)
RPb  VWI PL  5k
Rb   PL  0   5.1k
XU1C VWI VW P12 N12 VW TL074                  ; A3 suiveur
Rx   VW  REF 20k
Rh   CMP REF 1Meg
Rp   P5  CMP 2.2k
Ri   VM  VMC 10k
XU2  REF VMC P12 0 CMP LM393                  ; IN+ IN- VCC GND OUT (ordre à vérifier)
Rd1  P5  V25 10k
Rd2  V25 0   10k
XU2B SPK V25 P12 0 SPK33 LM393
VP33 P33 0 3.3
Rpu33 SPK33 P33 2.2k
Cd   CMP TRIG 1n
Rt   P5  TRIG 10k
D1   TRIG P5 1N4148
RT   P5  THR 18k
CT   THR 0   100n
Cctl CTL 0   10n
XU3  TRIG THR RST P5 CTL THR 0 P5 NE555       ; ordre des broches selon le modèle utilisé
RS   P5  THS 9.1k
CS   THS 0   10n
Cctl2 CTL2 0 10n
XU5  TRIG THS SPK P5 CTL2 THS 0 P5 NE555
Rpu2 SPK P5  4.7k
.tran 0 400m 0 10u
.end
```

## 5. Points de mesure et affectation des instruments

| TP | Signal | Attendu | Instrument |
|---|---|---|---|
| TP1 | `VIN` (stimulus) | 0 à 10 V | SDS CH1 ; USB-6210 AI1 ; SDM3045X (I = V_in / R_in) |
| TP2 | `M_N` = −V_m | 0 à −2 V | SDS (contrôle) |
| TP3 | `VM` | rampe exponentielle 0 → 2,02 V puis retour à 0 | **USB-6210 AI0** (±5 V, 16 bits, 10 kS/s) ; SDS CH2 |
| TP4 | `CMP` | 5 V, impulsion basse courte au seuil | SDS CH3 |
| TP5 | `TRIG` | impulsion basse ≈ 10 µs | SDS (contrôle) |
| TP6 | `RST` | impulsion 0/5 V de largeur t_ref (1,98 ms) | SDS CH4 |
| TP7 | `REF`, `VW` | `VW` ≈ 1,965 V ; `REF` = 2,024 V / 1,926 V selon l'état | SDM3045X |
| TP8 | `SPK` | impulsion 0/5 V de 100 µs | SDS ; AD2 CH1 |
| TP9 | `SPK33` | impulsion 0/3,3 V de 100 µs | **AD2 DIO0** ; Cmod A7 (phase 4) |
| — | +5 V, ±12 V | valeurs nominales | SDM3045X |

Notes :
- Les E/S numériques de l'AD2 et de la Cmod A7 sont en 3,3 V : les relier à `SPK33`, jamais à `SPK`.
- Le SDG1032X doit être réglé en charge « High-Z » (sinon l'amplitude affichée est fausse d'un facteur 2).
- Stimulus scripté : myDAQ AO0 (16 bits, 200 kS/s) ou AD2 W1 vers `VIN`. Le courant demandé (≤ 100 µA) est compatible avec les sorties AO.
- Masse : les DAQ passent par la même VM et le même PC ; éviter les boucles de masse en reliant chaque instrument à l'étoile de masse.

## 6. Procédure de montage et de test, étape par étape

Chaque étape : monter, alimenter, mesurer, noter dans `journal/` avant de passer à la suivante. Protocole figé par commit avant la mesure (convention du projet).

### J2.0 — Alimentations (sans CI)
1. Câbler rails, masse en étoile, condensateurs de découplage.
2. SPD3303X-E : CH1/CH2 en série à 12 V, limite 50 mA ; CH3 à 5 V.
3. Mesurer +12 V, −12 V, +5 V au SDM3045X. Courant affiché ≈ 0.

### J2.1 — Intégrateur à fuite + inverseur (A1, A2)
1. Monter U1, R_in, R_f, C_f, R3, R4. Mesurer d'abord C_f et R_f hors circuit ; noter les valeurs.
2. V_in = 0 : mesurer `VM` (décalage attendu < 10 mV).
3. Échelon : SDG1032X carré 0 / 1 V, 2 Hz (demi-période 250 ms ≫ 5τ), sur `VIN`.
   - `VM` monte vers 1,00 V (gain DC = R_f/R_in = 1).
   - τ = temps pour atteindre 63,2 % (0,632 V) ; attendu 10 ms ± 5 %.
   - Acquisition USB-6210 AI0 à 10 kS/s, ajustement exponentiel hors ligne.
4. Réponse en fréquence (AD2 analyseur de réseau, ou SDS Bode avec le SDG) : 1 Hz à 1 kHz, 0,5 V ; attendu f_c = 15,9 Hz, pente −20 dB/déc, gain DC 0 dB.
5. Vérifier la linéarité : V_in = 1, 2, 5, 10 V en DC → `VM` = V_in (pas de saturation avant ±10 V environ).

### J2.2 — Comparateur à hystérésis (U2), isolé
1. Monter U2 et ses passifs ; **ne pas** relier R_i à `VM` : l'attaquer avec le générateur.
2. Triangle 0 à 3 V, 1 Hz sur l'entrée de R_i. Observer `CMP` (SDS) en mode XY ou en temporel.
3. Vérifier la plage : P_th en butée basse puis haute, V_w = 1,02 V puis 3,01 V au SDM3045X.
4. Régler P_th pour V_w = 1,965 V. Mesurer V_TH+ (front descendant de `CMP` sur la montée) et V_TL (front montant sur la descente) ; attendu 2,02 V et 1,93 V (ΔV ≈ 98 mV).
   Au SDM3045X, mesurer `REF` dans les deux états (forcer l'entrée de R_i à 0 V puis à 3 V).
5. Vérifier l'absence d'oscillation sur les fronts (sinon : découplage, fils plus courts, R_h plus faible).

### J2.3 — Monostables U3 et U5, sortie 3,3 V, isolés
1. Monter U3, U5, R_T, C_T, R_S, C_S, les deux 10 nF, le différentiateur C_d / R_t / D1, R_pu, R_pu2 et la 2ᵉ moitié du LM393 (R_d1, R_d2, R_pu33 vers un 3,3 V de test : AD2 V+).
2. Attaquer le côté `CMP` de C_d avec un carré 0 / 5 V, 50 Hz, rapport cyclique 90 % (impulsion basse 2 ms).
3. Mesurer la largeur de `RST` : attendu 1,98 ms (± tolérance de C_T ; noter la valeur mesurée, c'est le t_ref du modèle).
4. Mesurer la largeur et l'amplitude de `SPK` : attendu 100 µs, ≈ 5 V (noter V_SPK, il fixe la charge synaptique).
5. `SPK33` : 0 / 3,3 V, retard ≈ 1 µs sur `SPK`, fronts propres.
6. Monter à 400 Hz : chaque front descendant doit donner une impulsion ; au-delà de ≈ 500 Hz, des fronts sont ignorés par U3 (comportement réfractaire voulu ; U5 n'est pas bridé seul, il l'est en boucle fermée par le maintien de V_m à 0).

### J2.4 — Remise à zéro (U4 + R_s), commandée par le générateur
1. Monter U4, R_s et D2 ; A (U4.11) relié au générateur (U3 débranché de `RST`) (carré 0 / 5 V, 20 Hz, impulsion haute 2 ms), pas encore au 555.
2. V_in = 1,5 V DC (sous le seuil).
3. Observer `VM` : chute à ≈ 0 V à chaque impulsion (décharge ≈ 26 µs), maintien à 0 pendant 2 ms, puis recharge exponentielle.
4. Mesurer la marche résiduelle à l'ouverture (injection de charge, attendue < 1 mV), la valeur de `VM` pendant le maintien et le temps de décharge (attendu ≈ 35 µs de constante de temps).
5. Fuite à l'état ouvert : V_in = 0, C_f chargé puis interrupteur ouvert ; comparer la décroissance de `VM` à τ (un écart signale une fuite du CD4053B ou de D2).

### J2.5 — Fermeture de la boucle : neurone complet
1. Relier `VM` → R_i (U2.2), `CMP` → C_d, `RST` → A (U4.11) du CD4053B.
2. V_in = 0 puis montée lente en DC (SPD non, car résolution trop grossière ; utiliser le SDG en DC, la myDAQ ou l'AD2) :
   - sous 2,02 V : aucune décharge, `VM` plafonne à V_in ;
   - juste au-dessus : décharge à basse fréquence (rhéobase) ; noter V_in au premier spike.
3. Mesurer f à V_in = 2,5 / 3 / 4 / 5 / 8 / 10 V (compteur de l'oscilloscope ou intervalles entre spikes à l'AD2) ; comparer au tableau 2.5.
4. Capturer V_m (USB-6210) et `SPK33` (AD2 DIO0) simultanément sur 2 s à V_in = 3 V : forme en dents de scie, plateau à 0 V de durée t_ref, un spike de 100 µs au début de chaque plateau.
5. Bonus labo : tourner P_th et observer la rhéobase et la fréquence suivre la formule.
6. Le balayage f-I automatisé et l'analyse des écarts relèvent de la phase 3 (J3.x).

Critères de réussite LIF-01 : τ, V_th, t_ref mesurés à ± 5 % des valeurs nominales (ou connus précisément), f-I mesurée à ± 5 % de la formule recalculée avec les valeurs mesurées.

## 7. Nomenclature (BOM)

| Qté | Réf. | Composant | Notes / alternatives |
|---|---|---|---|
| 1 | U1 | TL074 (DIP-14), en stock | NE5532 / LM358 + R_c 47 kΩ ∥ 100 nF (voir §2.1) |
| 1 | U2 | LM393 (DIP-8), en stock | LM339 (quadruple, brochage différent) |
| 2 | U3, U5 | NE555 (DIP-8) | U5 : CD4047 en variante |
| 1 | U4 | CD4053BE (DIP-16) | en stock ; DG412 / ADG412 si disponibles plus tard (R_on plus faible) |
| 3 | R_in, R_f, (R_in2) | 100 kΩ 1 % | |
| 2 | R3, R4 | 10 kΩ 1 % | |
| 1 | R_s | 220 Ω | |
| 1 | R_a | 10 kΩ 1 % | |
| 1 | P_th | 10 kΩ multitour (type 3296) | |
| 1 | R_b | 5,1 kΩ 1 % | |
| 1 | R_x | 20 kΩ 1 % | |
| 1 | R_h | 1 MΩ | |
| 1 | R_o1 | 1 kΩ | |
| 1 | R_p | 2,2 kΩ | |
| 3 | R_i, R_d1, R_d2 | 10 kΩ | |
| 1 | R_t | 10 kΩ | |
| 1 | R_T | 18 kΩ 1 % | |
| 2 | C_f, C_T | 100 nF film MKT/PP 5 % | C_f : 47 nF / 220 nF pour τ = 5 / 20 ms |
| 1 | C_d | 1 nF céramique C0G | |
| 2 | — | 10 nF céramique | CTRL des 555 |
| 1 | R_S | 9,1 kΩ 1 % | |
| 1 | C_S | 10 nF film ou C0G | |
| 1 | R_pu33 | 2,2 kΩ | |
| 5 | — | 100 nF céramique | découplage |
| 3 | — | 10 µF électrolytique 25 V | entrée des rails |
| 2 | D1, D2 | 1N4148 | pas de Schottky pour D2 (fuite) |
| 2 | R_pu, R_pu2 | 4,7 kΩ | rappels de `RST` et `SPK` |

## 8. Choix (validés par Steve, 2026-12-08)

1. Interrupteur de reset : CD4053B (en stock), alimenté en +5 V / 0 / −12 V ; ADG513 en option.
2. Impulsion de sortie : spike court de 100 µs (U5), séparé de t_ref (U3, reset).
3. Valeurs nominales : τ = 10 ms, V_th ≈ 2,0 V, t_ref ≈ 2 ms, R_in = R_f.
4. Seuil réglable et borné : multitour 10 kΩ, ≈ 1,1 à 3,0 V.
5. `SPK` interne en 5 V ; sortie `SPK33` en 3,3 V pour la Cmod A7 et l'AD2.

## 9. Fichiers associés (à venir)

- `hardware/lif-01/bom/` : BOM en CSV une fois les composants confirmés.
- `hardware/lif-01/kicad/` : schéma KiCad.
- `simulation/spice/lif-01.asc` : J1.2, à partir de la netlist §4.
- `simulation/modeles/` : J1.1, modèle Python avec les valeurs de §2.
