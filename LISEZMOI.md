<div align="center">

# roue12

**Crible de premiers segmenté — roue mod 30, cinq étages de balayage, OpenMP**

[![CI](https://github.com/nicoa2701/sieve/actions/workflows/ci.yml/badge.svg)](https://github.com/nicoa2701/sieve/actions/workflows/ci.yml)
[![Licence](https://img.shields.io/badge/licence-BSD--2--Clause-blue.svg)](LICENSE)
[![Langage](https://img.shields.io/badge/langage-C11-00599C.svg)](main12.c)
[![Parallèle](https://img.shields.io/badge/parall%C3%A8le-OpenMP-orange.svg)](#parallélisme)
[![Dépendances](https://img.shields.io/badge/d%C3%A9pendances-aucune-success.svg)](#démarrage-rapide)

*Compte les premiers jusqu'à une borne, ou dans un intervalle arbitraire, jusqu'à 2⁶⁴ − 1.*

**Français** · [English](README.md)

</div>

---

```console
$ ./roue12 1e12
Found 37607912018 primes up to 1000000000000 using 16 threads, segment 2048 KiB in 8.961s
```

> **π(10¹⁵) = 29 844 570 422 669** — compté en 5 h 12 min sur un Ryzen 7 9700X.

---

## Démarrage rapide

```bash
make            # -O3 -march=native -fopenmp
./roue12 1e12   # les premiers jusqu'à 10¹²
```

Aucune dépendance en dehors de la libc et d'OpenMP. `make` annonce le
compilateur et le palier SIMD retenu pour le pré-crible ; `make simd` détaille
la détection.

Le compilateur est le premier de `gcc-16`, `gcc-15`, `gcc-13` qui soit installé,
à défaut le `cc` du système. Un `CC` explicite l'emporte toujours — `make CC=clang` — et
la liste de recherche est elle-même surchargeable :
`make CC_PREFERRED="gcc-14 gcc-13"`.

```bash
./roue12 1e13 -d 1e11   # compte dans [10¹³, 10¹³ + 10¹¹]
./roue12 1e12 -v        # montre le dimensionnement retenu
./roue12 1e12 -e        # part tout de suite, sans attendre une machine calme
make check              # 130 contrôles de validation
make sanitize           # ASan + UBSan, les deux variantes SINK_TAIL
```

---

## Mesures

### Provenance

| | |
|:--|:--|
| **Commit** | [`6818449`](../../commit/6818449) |
| **Date** | 2026-09-14, 18:36 → 18:41 (UTC) — 10¹⁴ : 16:12 → 16:37 — 10¹⁵ : 10:50 → 16:02 |
| **CPU** | AMD Ryzen 7 9700X — 8 cœurs / 16 threads |
| **Threads utilisés** | 16 |


| Borne | π(N) | Temps | Croissance / décade |
|:--|--:|--:|--:|
| 10¹¹ | 4 118 054 813 | 0,698 s | — |
| 10¹² | 37 607 912 018 | 8,794 s | ×12,60 |
| 10¹³ | 346 065 536 839 | 113,0 s | ×12,85 |
| 10¹⁴ | 3 204 941 750 802 | 1 507,7 s | ×13,35 |
| 10¹⁵ | 29 844 570 422 669 | 18 709,5 s | ×12,41 |

Les cinq bornes sortent du même binaire, qui porte le code de
[`6818449`](../../commit/6818449) — les commits suivants ne touchent que la
documentation : 10¹⁵ de 10:50 à 16:02, 10¹⁴ de 16:12 à 16:37, puis 10¹³ à
10¹¹ enchaînées de 18:36 à 18:41.

Le facteur de croissance reste entre **×12,4 et ×13,4 par décade** sur les
cinq bornes : un surcoût stable au-dessus du ×10 de la plage
elle-même, sans décrochage quand la fenêtre de travail déborde chaque niveau de
cache.

Les cinq bornes tombent à **+0,1 %, +0,0 %, −0,5 %, −0,9 % et −1,3 %** des
valeurs de [`e49cff4`](../../commit/e49cff4) mesurées le 2026-09-07. Un seul
changement sépare les deux : [`6818449`](../../commit/6818449) fait d'une
entrée de seau un test au lieu d'une boucle quand son pas de roue couvre la
fenêtre, puisqu'elle ne peut alors marquer qu'une fois — −1,3 % sur la fenêtre
[10¹⁵, +10¹²] mesurée en alternance.

Il n'agit que sur les premiers rangés dans les seaux, au-delà de 5 242 880
avec un segment de 2048 KiB, donc à partir de 2,75·10¹³ environ. 10¹¹ et 10¹²
retombent sur leurs valeurs ; à 10¹³, où le changement ne sert pas, −0,5 % est
la bande d'un passage. Au-delà, le gain suit la part de l'intervalle criblée
en régime de seaux : 72 % à 10¹⁴, 97 % à 10¹⁵. Trois passages du même code à
10¹⁵ font en moyenne 18 781,4 s, −0,95 % de `e49cff4`, sur une étendue de
0,94 % — un passage de l'un ou l'autre commit ne fixe pas l'amplitude.

Face aux valeurs de [`5dbf4d5`](../../commit/5dbf4d5) du 2026-09-03, avant
les trois correctifs du criblage du 2026-09-07
([`aa56b2c`](../../commit/aa56b2c), [`7c3ddfc`](../../commit/7c3ddfc),
[`f6435c1`](../../commit/f6435c1)), les cinq bornes sont à −2,4 %, −3,6 %,
−2,7 %, −1,2 % et −2,9 %.

Les cinq comptages reproduisent les valeurs connues de la fonction de compte
des premiers π(N).

<details>
<summary><b>Méthode de mesure</b></summary>

<br>

Pour que les chiffres ci-dessus veuillent dire quelque chose, et pour qui
voudrait les reproduire :

- mesurer sur une machine par ailleurs au repos ;
- garder le même nombre de threads et le même dimensionnement entre les passages ;
- laisser le CPU refroidir entre deux mesures longues ;
- éviter toute charge de fond ;
- relever la fréquence CPU et l'éventuel throttling thermique aux grandes bornes.

Les passages longs comme 10¹⁴ et 10¹⁵ sont particulièrement sensibles à la
fréquence soutenue et au refroidissement. Le protocole complet, et la campagne
courante avec l'ablation de chaque étage à trois bornes, sont dans
[`MESURES.md`](MESURES.md).

Le tableau ci-dessus est un passage unique par borne, sans refroidissement
systématique — ce qu'une mesure de 113 s ou de 1 508 s tolère bien mieux
qu'une mesure de quelques centaines de millisecondes, où la campagne relève
jusqu'à 10 % d'écart entre séries indépendantes.

</details>

---

## Comment ça marche

### Une roue mod 30 — un octet pour 30 entiers

Les multiples de 2, 3 et 5 ne sont jamais représentés. Seuls les huit résidus
premiers à 30 peuvent être premiers, si bien qu'un seul octet porte une plage
entière de 30 entiers, un bit par résidu :

| bit | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **résidu mod 30** | 1 | 7 | 11 | 13 | 17 | 19 | 23 | 29 |

Soit 73 % des entiers éliminés avant même que le crible ne commence — un octet
pour 30 entiers, contre un octet pour 16 dans un crible sur les seuls impairs.

Pour un premier `p`, un **tour** de roue couvre 30p entiers, exactement `p`
octets, et raye exactement 8 multiples — un par classe de résidu. Les décalages
en octets de ces 8 multiples à l'intérieur d'un tour sont les mêmes d'un tour à
l'autre : un tour se compile donc en une séquence déroulée fixe de 8 écritures
masquées et d'un pas `+p`. Le masque à appliquer ne dépend que de la classe de
résidu de `p` et de celle du multiple, ce qu'une table 8×8 précalculée donne
directement.

### Crible segmenté

La plage n'est jamais matérialisée. Elle est parcourue par segments dimensionnés
à l'exécution d'après les caches réellement détectés sur la machine, chaque
thread possédant son propre bitset de segment. Seuls les premiers de base
jusqu'à √N sont partagés.

### Pré-crible

Les premiers jusqu'à 113 ne sont jamais criblés. Leur motif combiné est
périodique, donc précalculé une fois pour toutes : les premiers sont répartis en
groupes dont la période — le produit des premiers du groupe — tient en cache, et
chaque segment est *initialisé* par un `ET` entre ces tables, quatre par passe,
au lieu d'être rempli de uns puis balayé. Intrinsèques AVX-512 quand la cible
les a, C portable vectorisable sinon.

### Les cinq étages

Le coût du rayage des multiples de `p` est dominé par le comportement du cache,
lequel dépend de la taille de son tour (`p` octets) au regard de la fenêtre de
travail. Chaque premier est donc dirigé vers l'étage qui correspond à son pas :

```mermaid
flowchart LR
    P["premier p<br/><i>tour = p octets</i>"] --> D{taille du tour}
    D -->|≤ bloc L1| A["<b>Bloc L1</b><br/><code>-b</code>"]
    D -->|≤ tranche L2| B["<b>Tranche L2</b><br/><code>-B</code>"]
    D -->|≤ plaque| C["<b>Plaque</b><br/><code>-S</code>"]
    D -->|≤ segment| E["<b>Bande directe</b><br/><code>-J</code>"]
    D -->|> segment| F["<b>Seaux</b><br/><code>-K</code>"]
```

| Étage | Drapeau | S'applique à |
|:--|:-:|:--|
| **Bloc L1** | `-b` | les plus petits premiers ; le segment est balayé bloc par bloc pour que la fenêtre de travail reste en L1 |
| **Tranche L2** | `-B` | tour plus grand que le bloc, tenant encore dans une tranche taillée sur le L2 |
| **Plaque** | `-S` | quatrième étage, entre la tranche et le segment entier |
| **Bande directe** | `-J` | une passe droite sur tout le segment |
| **Seaux** | `-K` | les grands premiers, qui ne touchent une fenêtre donnée qu'une fois au plus |

Chaque étage s'éteint à `0` — c'est ainsi que se mesure la contribution propre
de chacun. `-v` rapporte les tailles retenues et le nombre de premiers tombés
dans chaque étage :

```console
$ ./roue12 1e12 -d 1e8 -v
Found 3618282 primes between 1000000000000 and 1000100000000
Wheel: 30
Threads: 8
Segment: 1024 KiB bitset (par thread, plafond L3 par thread (plaque))
Candidates/segment: 8388608
L1 block: 16 KiB, 1870 prime(s) blocked, p <= 16381
L2 chunk: 32 KiB, 1612 prime(s), p <= 32749
L2 slab: 128 KiB, 8739 prime(s), p <= 131071
Seaux: fenetre 32 KiB, 64 anneau(x), p > 2621440, marche roue 210
Presieve: primes <= 113 (27), 12 tables fused, 3 passe(s), 67 KiB
Chunks: 4 of 1 segment(s)
Time: 0.019025 s
```

<sub>Dimensionnement d'un i5-9300HF à 4 cœurs, pas de la machine de mesure. Le
verbeux nomme la tranche <code>L2 chunk</code> et la plaque <code>L2 slab</code>.</sub>

### Les seaux, pour les grands premiers

Passé une certaine taille, un premier marque si rarement que parcourir tout le
segment pour lui n'est plus que défaut de cache. Un tel premier est rangé dans
le seau de la **fenêtre** où il marquera la prochaine fois. Vider une fenêtre ne
parcourt alors que les premiers qui y ont effectivement du travail : chacun
reprend où il s'était arrêté, marque tant qu'il reste dans la fenêtre, puis est
reclassé dans la fenêtre où il retombe.

Les seaux sont des blocs de taille fixe recyclés dans un anneau : en régime
établi, plus aucune allocation. Le parcours emprunte une roue mod 210, ce qui
atteint les marques successives sans recalculer de division.

### Parallélisme

OpenMP sur des chunks de segments, que les threads se volent — huit chunks par
thread par défaut, de sorte qu'un chunk lent ne puisse immobiliser un cœur.
Chaque thread porte son propre segment, ses propres curseurs et son propre
anneau de seaux ; rien n'est partagé sur le chemin d'écriture. Le comptage final
est un popcount sur le bitset.

**Le nombre de threads suit le travail.** Chaque thread paie une mise en place
— sa création, son bitset de segment, ses curseurs, son anneau de seaux — donc
il en est lancé un par 10⁷ entiers à cribler, et pas davantage. Un intervalle
de moins de 2·10⁷ entiers tourne sur un seul thread, ce qui va 40 % plus vite
que d'en lancer seize pour un unique chunk ; à partir de 1,6·10⁸ tous les CPU logiques
travaillent. `-v` annonce le nombre retenu et dit quand il a été réduit.

---

## Utilisation

```
roue12 [BAS] HAUT [-d DIST] [-s KiB] [-b KiB] [-m N] [-B KiB]
       [-S KiB] [-L N] [-K KiB] [-J N] [-t THREADS] [-c SEGMENTS]
       [-p PMAX] [-Q N] [-e] [-v] [-h]
```

Un seul nombre compte les premiers jusqu'à `HAUT`. Deux nombres comptent
l'intervalle `[BAS, HAUT]`, bornes comprises. `-d DIST` reprend la convention de
primesieve — `roue12 1e13 -d 1e11`. **Le coût suit la largeur de l'intervalle**,
plus le pré-crible des premiers jusqu'à √HAUT.

La borne est 2⁶⁴ − 1. roue12 n'est pas taillé pour le sommet de la plage :
chaque chunk y réactive tous les premiers de base, 203 millions sous 2³². Et
au-delà de 4,6·10¹⁸ les seaux sont requis — `-K 0`, `-p` sous 7 ou un `-J`
démesuré sont refusés, un premier au-delà de 2³¹ débordant son curseur.

**Au-delà de 10¹⁰ nombres, roue12 attend une machine calme avant de partir** :
température basse ou stable, ventilateurs qui ne ralentissent plus, turbo
réellement disponible — 120 s au plus, puis il part quand même. Certains
portables froids arrêtent leurs ventilateurs et coupent le turbo tant qu'ils ne
tournent pas : un échauffement (*warmup*) de 20 s au plus les relance. Si le turbo est
bloqué (`intel_pstate/no_turbo`), il le réactive par `sudo`, qui peut demander
le mot de passe ; un refus du BIOS, fréquent juste après l'allumage, est
réessayé pendant 4 minutes environ. Fréquence, température et ventilateurs sont
donnés avant et après le calcul, sur la sortie d'erreur. L'attente n'entre pas
dans le temps affiché. La vitesse des ventilateurs vient de la commande
`hyper-ventilateurs` ; sans elle, ils sont dits illisibles et l'attente s'en
passe. `-e` supprime tout cela et part immédiatement.

<details>
<summary><b>Toutes les options</b></summary>

<br>

| Drapeau | Signification |
|:-:|:--|
| `-d DIST` | intervalle donné en largeur : `[DÉBUT, DÉBUT + DIST]` |
| `-s KiB` | taille du bitset par thread — par défaut amortie sur les premiers de la bande du milieu, plafonnée au L3 par thread |
| `-b KiB` | blocage L1 ; par défaut deux tiers du L1 de données, divisés par le nombre de threads qui se le partagent |
| `-m N` | nombre de premiers passant par le chemin bloqué (0 = automatique) |
| `-B KiB` | tranche L2 ; par défaut un quart du L2 par thread |
| `-S KiB` | plaque, le quatrième étage ; par défaut le L2 par thread. S'éteint d'elle-même quand elle viderait la bande du milieu |
| `-L N` | bande de la plaque, en plaques (défaut 1 ; l'élargir a été mesuré perdant) |
| `-K KiB` | fenêtre de seau ; par défaut la tranche L2, ramenée à la puissance de deux qui pave le segment |
| `-J N` | frontière du seau, en fenêtres (0 = automatique : 2,5 segments) |
| `-t N` | nombre de threads. Par défaut, le travail disponible divisé par la part minimale d'un thread (10⁷ entiers, ou √HAUT/5 au-delà de 2,5·10¹⁵), plafonné aux CPU logiques — un intervalle de moins de 2·10⁷ entiers tourne sur un seul thread. Une valeur explicite est honorée telle quelle |
| `-c SEG` | segments par chunk, l'unité que les threads se volent (défaut : 8 chunks par thread) |
| `-p PMAX` | borne du pré-crible (défaut 113, 0 pour désactiver) |
| `-Q N` | distance de préchargement du vidage des seaux, en entrées (défaut 32) |
| `-e` | départ immédiat : ni attente, ni réactivation du turbo, ni état de la machine. Sans effet jusqu'à 10¹⁰ nombres, où le départ est toujours immédiat |
| `-v` | récapitulatif détaillé au lieu de la ligne unique |
| `-h` | aide |

Chacun des cinq étages s'éteint à `0`.

</details>

---

## Bibliothèque

Le même fichier donne aussi une bibliothèque. `make` construit avec le
programme `libroue12.a` — `main12.c` compilé sans sa ligne de commande — et
[`roue12.h`](roue12.h) déclare cinq fonctions sous les noms et les signatures
de la bibliothèque `crible` : un programme écrit contre `crible.h` se relie à
roue12 sans changer une ligne de source.

| Fonction | Rôle |
|:--|:--|
| `crible_count_primes` | nombre de premiers de `[début, fin]`, en parallèle |
| `crible_count_points` | comptes à plusieurs points croissants en un seul crible, sur le thread appelant |
| `crible_foreach_seg` | parcours des premiers dans l'ordre, par lots, sur le thread appelant |
| `crible_set_threads`, `crible_get_threads` | plafond de threads de `crible_count_primes` |

```bash
make lib                              # libroue12.a seule
cc prog.c libroue12.a -fopenmp -lm    # édition des liens
```

Ce qui diffère de `crible` :

- la borne haute est la même, 2⁶⁴ − 1, mais elle pèse : au sommet de la
  plage il faut les 203 millions de premiers sous 2³², 813 Mo gardés ;
- `crible_foreach_seg` ne parcourt que les premiers, pas les k-uplets, et
  prend `segment_bytes` pour un plancher : roue12 choisit son segment ;
- les deux fonctions à thread appelant ne lancent jamais de thread, quel que
  soit le segment demandé.

Les premiers de base sont gardés d'un appel à l'autre et partagés entre les
threads — une seule table, 23 Mo pour cribler jusqu'à 10¹⁶, 813 Mo jusqu'à
2⁶⁴ − 1. Toutes les fonctions sont sûres en contexte multi-thread, sauf
`crible_set_threads`.

---

## Validation

```bash
make check         # 130 contrôles, 0 échec
make check-api     # la bibliothèque : 17 150 contrôles, 0 échec
make check-crible  # les mêmes appels liés à crible, résultats identiques
make check-arith   # l'arithmétique du sommet de la plage, sur 128 bits
make check-haut    # 10¹⁹ et le voisinage de 2⁶⁴ : 1,6 Go, plusieurs secondes
make sanitize      # ASan + UBSan, les deux variantes SINK_TAIL
```

`make check` rejoue π(10ⁿ) contre les valeurs connues, les cas limites, les
intervalles hauts, 60 intervalles aléatoires contre une référence indépendante,
la cohérence sous quatorze configurations d'étages, et une régression par défaut
corrigé. Le protocole est figé dans [`check.sh`](check.sh) et rejouable.

`make check-api` confronte les cinq fonctions de la bibliothèque à un crible
naïf, aux valeurs connues de π et à Miller-Rabin aux grandes bornes, appels
simultanés depuis plusieurs threads compris ; le programme est
[`test_api.c`](test_api.c). `make check-crible` relie ce même programme à une
`libcrible.a` — `CRIBLE_LIB=chemin`, que ce dépôt ne construit pas — et exige
des deux bibliothèques les mêmes résultats.

Le haut de la plage a ses deux contrôles. `make check-arith` confronte à une
référence sur 128 bits les deux calculs de l'activation qui frôlent 2⁶⁴ — le
plafond de `low / p` et l'octet du premier multiple — sans cribler, donc en
une seconde sur n'importe quelle machine. `make check-haut` crible pour de
bon : les valeurs connues à 10¹⁸, 10¹⁹ et sous 2⁶⁴, des fenêtres contre
Miller-Rabin jusqu'au dernier entier, et le refus des réglages sans seaux.
Il demande tous les premiers sous 2³², 813 Mo gardés et de l'ordre de 1,6 Go
le temps de les construire : `make check` et `make check-api` s'arrêtent à
10¹⁸ pour rester légers.

La compilation est sans un seul avertissement sous `-Wall -Wextra`, y compris
sans `-fopenmp`, avec `-DRECOMPUTE_TURN=1` et en bibliothèque (`-DROUE12_LIB`).

---

## Documentation

| Fichier | Contenu |
|:--|:--|
| [`MESURES.md`](MESURES.md) | la campagne de mesures courante, réécrite à chaque nouvelle |
| [`BUG.md`](BUG.md) | chaque défaut trouvé, avec son diagnostic et son correctif |
| [`HISTORIQUE.md`](HISTORIQUE.md) | le récit chronologique du travail |

---

## Licence

BSD 2-Clause — voir [`LICENSE`](LICENSE).
