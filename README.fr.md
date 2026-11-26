<p align="center">
  <img src="./media/photos/project/front_view.png" alt="Hsiwu — vue de face" width="800"/>
</p>

<h1 align="center">Hsiwu</h1>

<p align="center">
  <strong>Système biomimétique de battement d'ailes de chauve-souris à trois segments, entièrement analogique</strong>
  <br>
  Sans MCU · trois canaux analogiques réglables indépendamment · six actionneurs symétriques
</p>

<p align="center">
  <a href="./LICENSE.md"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="Licence : MIT"></a>
  <img src="https://img.shields.io/badge/SolidWorks-2025-e63946?logo=dassault-systemes&logoColor=white" alt="SolidWorks 2025">
  <img src="https://img.shields.io/badge/Altium_Designer-2025-00a0e3?logo=altium-designer&logoColor=white" alt="Altium Designer 2025">
  <img src="https://img.shields.io/badge/Make-FDM_3D_Print-f57c00" alt="Impression 3D FDM">
  <img src="https://img.shields.io/badge/Control-Pure_Analog-f0c040" alt="Commande entièrement analogique">
  <br>
  <a href="./README.md">English</a> | <a href="./README.zh-CN.md">中文版本</a> | <a href="./README.fr.md">Français</a>
</p>

---

<p align="center">
  <img src="./media/figures/system_overview.png" alt="Vue d'ensemble du système Hsiwu" width="100%"/>
  <br>
  <em><strong>Figure 1 — Vue d'ensemble du système.</strong> (a) Architecture mécanique : deux ailes, trois segments par aile, six actionneurs symétriques ; le prototype actuel est une tringlerie squelettique sans membrane. (b) Chaîne de commande analogique et d'alimentation : un rail unique de 5,0 V, obtenu par élévation depuis 3,7 V, alimente trois canaux NE555 libres, un inverseur 74HC04 et trois doubles ponts en H L293D ; chaque pilote alimente une paire de moteurs symétriques. (c) Temporalité et validation au banc : environ 4,8 Hz, période de 208 ms, rapport cyclique d'environ 67 %, avec sorties complémentaires. Les essais au banc confirment le rail 5 V et l'oscillation des canaux ; le battement complet et la portance restent non mesurés.</em>
</p>

## En un coup d'œil

| Paramètre | Valeur |
|---|---|
| Alimentation | Batterie LiPo 1S de 3,7 V |
| Rail moteur | 5,0 V par convertisseur élévateur MT3608 (V<sub>out</sub> ≈ 4,96 V) |
| Commande | 3× NE555 astable → 74HC04 → 3× L293D |
| Actionneurs | 6× moteurs CC à cloche avec réducteur (3 par aile) |
| Canaux indépendants | 3 ; chacun pilote une paire de moteurs symétriques |
| Point de conception | f ≈ 4,8 Hz, T ≈ 208 ms, rapport cyclique ≈ 67 % |
| PCB | 19 × 80 mm, 2 couches, contour personnalisé |
| MCU / firmware | Aucun |
| État du prototype | Mécanisme testé au banc ; pas de membrane, pas d'essai en vol ni de mesure de portance |

---

## Origine du nom

<p align="center">
  <img src="./media/photos/hsiwu/hsiwu.png" alt="Hsi Wu — démon du ciel de Jackie Chan Adventures" width="300"/>
  <br>
  <em><strong>Hsi Wu</strong> (西木 / Xī Mù), le démon du ciel de <strong>Jackie Chan Adventures</strong>.</em>
</p>

Le nom du projet, **Hsiwu**, provient de **Hsi Wu** (西木), le **démon du ciel** à l'apparence de chauve-souris de *Jackie Chan Adventures* (《成龙历险记》). Un hommage approprié : comme Hsi Wu régnait sur le ciel avec ses ailes segmentées et changeantes, ce prototype reproduit l'articulation segmentée d'une aile de chauve-souris — ici sous forme de squelette mécanique, l'intégration de la membrane restant à faire.

> L'image du personnage Hsi Wu n'est utilisée que comme référence de nommage ; elle reste la propriété de ses ayants droit.

---

## À propos du projet

**Hsiwu** est un prototype biomimétique de battement d'ailes de chauve-souris. Contrairement à une aile rigide monosegment, il divise chaque aile en trois segments entraînés indépendamment — **bord d'attaque**, **section médiane** et **bord de fuite** — avec un moteur CC à cloche avec réducteur par segment. Les deux ailes sont des images miroir ; six moteurs sont donc pilotés par trois canaux analogiques indépendants.

La référence cinématique est *Rhinolophus luctus* (woolly horseshoe bat) et les travaux prototypes de Qi & Zhang, « Design and Manufacture of Bionic Bat Aircraft » (2020). Le mécanisme à quatre barres manivelle-culbuteur de cet article est conservé ici comme **référence cinématique**. Le prototype réel couple toutefois chaque moteur à une vis de transmission ; l'écrou entraîne la tringlerie du segment et le pont en H inverse le moteur à chaque demi-cycle. Cette différence est explicitement illustrée en **Figure 5** et doit être confirmée sur `final_assembly.SLDASM` avant publication.

L'architecture de commande est délibérément **sans MCU** : trois multivibrateurs astables NE555 fixent le rythme de battement, un 74HC04 fournit les phases complémentaires et trois doubles ponts en H L293D pilotent les six moteurs. L'alimentation provient d'une seule cellule LiPo de 3,7 V élevée à un rail de 5,0 V. Aucun microcontrôleur, firmware ou logique programmable n'est utilisé.

**État actuel.** L'électronique et le mécanisme ont été construits et testés au banc. Le prototype n'embarque pas encore de membrane alaire ; la masse, l'envergure, l'angle de battement, la portance et le vol n'ont pas été mesurés. Les valeurs de 205 mm d'envergure, 17,81 g, 70°, 10 Hz et 0,16 N de l'article de référence sont des **valeurs de référence, et non des mesures de ce prototype**.

---

## Caractéristiques clés

- **Trois canaux analogiques réglables indépendamment** — trois NE555 astables fixent le rythme ; chaque canal dispose de son propre potentiomètre de réglage de 100 kΩ pour la fréquence et la phase.
- **Six actionneurs symétriques** — trois segments par aile, chacun avec son propre moteur CC à cloche avec réducteur ; un double pont en H L293D pilote une paire symétrique (M1/M2, M3/M4, M5/M6).
- **Commande entièrement analogique** — temporisation NE555, inversion 74HC04 et ponts en H L293D uniquement ; aucun MCU ni firmware.
- **Rail 5 V unique** — une LiPo de 3,7 V est élevée à 5,0 V par un MT3608 ; le même rail alimente les circuits logiques et les pilotes moteur. Il n'y a ni LDO ni protection contre l'inversion de polarité en révision 1.0.
- **PCB au contour personnalisé** — carte de 19 × 80 mm, 2 couches, profilée pour le support central ; fichiers Gerber, BOM et pick-and-place inclus.
- **Conception mécanique modulaire** — sources SolidWorks, 14 pièces structurelles imprimables, six types de tringleries et visserie M2/M3 standard.
- **Référence explicite** — le mécanisme manivelle-culbuteur de l'article et la chaîne à vis du prototype sont dessinés côte à côte (Figure 5), sans confusion.

---

## Architecture du système

### 1. Chaîne de commande analogique et d'alimentation

<p align="center">
  <img src="./media/figures/electronics_architecture.png" alt="Architecture électronique Hsiwu" width="100%"/>
  <br>
  <em><strong>Figure 2 — Architecture électronique (révision 1.0).</strong> À gauche : le chemin d'alimentation. Une LiPo 1S de 3,7 V entre par le connecteur XH-2A (U9) et l'interrupteur SW2 ; le MT3608 (U4) élève la tension à 5,0 V avec L1 = 10 µH, D1 = SS34, C1/C2 = 22 µF et un diviseur de retour 16 kΩ/2,2 kΩ. D1 est la diode de redressement du convertisseur élévateur, pas une diode de protection contre l'inversion de polarité. À droite : trois canaux libres. Chaque NE555 (U6–U8, SOIC-8) pilote une porte 74HC04 (U5, SOIC-14) et un L293D (U1–U3, L293DD, SOP-20). Chaque L293D utilise ses deux ponts en H pour piloter une paire de moteurs symétriques. Le point de conception est f ≈ 4,8 Hz avec un rapport cyclique d'environ 67 %.</em>
</p>

| Bloc | Composants (révision 1.0) | Fonction |
|---|---|---|
| **Entrée batterie** | U9 XH-2A, SW2 | Entrée LiPo 1S 3,7 V et interrupteur principal |
| **Élévateur** | U4 MT3608, L1 10 µH, D1 SS34, C1/C2 22 µF, R1 16 kΩ / R2 2,2 kΩ | 3,7 V → 5,0 V ; V<sub>out</sub> ≈ 4,96 V |
| **Temporisation** | U6–U8 NE555DR (SOIC-8) ; R3/R5/R7 = 10 kΩ ; R4/R10/R11 = 100 kΩ ajustables ; C3/C5/C7 = 10 µF | Trois canaux astables à environ 4,8 Hz |
| **Inversion de phase** | U5 74HC04D (SOIC-14), trois portes utilisées | Sorties complémentaires /SA, /SB, /SC |
| **Commande moteur** | U1–U3 L293DD013TR (SOP-20), deux ponts en H par circuit | Six moteurs par paires symétriques |
| **Indicateur** | LED1 + R6 1 kΩ sur le rail 5 V | Indication de mise sous tension |

**Équations clés** (NE555 astable) :

```
f = 1,44 / ((R_A + 2R_B) · C)
duty = (R_A + R_B) / (R_A + 2R_B)
```

Au point de conception, R<sub>A</sub> ≈ 10 kΩ (potentiomètre de 100 kΩ réglé près de 10 kΩ), R<sub>B</sub> = 10 kΩ et C = 10 µF, donc f ≈ 4,8 Hz et un rapport cyclique ≈ 67 % ; la période est ≈ 208 ms, avec t<sub>H</sub> ≈ 139 ms et t<sub>L</sub> ≈ 69 ms. La plage de réglage couvre environ 1,2–7,2 Hz.

**Correspondance des canaux.**

| Canal | NE555 | Ajustable | L293D | Réseaux moteur |
|---|---|---|---|---|
| A | U6 | R10 | U1 | M1 / M2 |
| B | U7 | R4 | U2 | M3 / M4 |
| C | U8 | R11 | U3 | M5 / M6 |

Les trois canaux partagent le rail 5 V mais **ne sont pas synchronisés de manière matérielle**. Ils démarrent à proximité puis dérivent avec les tolérances des composants ; réglez R4/R10/R11 pour la fréquence et la phase. L'affectation moteur-segment est définie par le faisceau ; vérifiez l'appairage M1–M6 sur la sérigraphie du PCB avant le câblage.

> **Notes de révision.** D1 est la diode de redressement de l'élévateur ; le chemin d'entrée n'a pas de protection contre l'inversion de polarité en révision 1.0. Les trois entrées inutilisées du 74HC04 (4A/5A/6A, broches 9/11/13) sont laissées flottantes sur la carte actuelle ; ajoutez des résistances de tirage à la masse ou reliez-les à GND dans une future révision.

<p align="center">
  <img src="./media/photos/project/PCB_Base_doc.png" alt="Schéma EasyEDA original" width="700"/>
  <br>
  <em><strong>Schéma source de la Figure 2.</strong> Le schéma EasyEDA original utilisé pour produire le dessin ci-dessus. Le PDF complet est <a href="./electronics/PCB_Base.pdf">electronics/PCB_Base.pdf</a>.</em>
</p>

### 2. Relations temporelles et de phase

<p align="center">
  <img src="./media/figures/signal_timing.png" alt="Temporalité des canaux Hsiwu" width="100%"/>
  <br>
  <em><strong>Figure 3 — Temporalité et phase des canaux.</strong> Trois sorties NE555 (SA, SB, SC) et leurs compléments 74HC04 (MA, MB, MC) au point de conception. Le temps haut est d'environ 139 ms et le temps bas d'environ 69 ms, soit une période de 208 ms et un rapport cyclique ≈ 67 %. Les décalages de phase sont illustratifs : les canaux sont libres et ne sont pas synchronisés de manière matérielle. Chaque canal pilote une paire de moteurs symétriques.</em>
</p>

Le pont en H est piloté par une paire complémentaire : lorsque SA est haut et /SA bas, le moteur tourne dans un sens ; lorsque SA est bas et /SA haut, il tourne dans l'autre sens. Le moteur oscille donc au même rythme d'environ 4,8 Hz que le temporisateur. Le rapport cyclique de 67 % rend les courses aller et retour volontairement asymétriques ; l'aile peut être réglée en modifiant R<sub>A</sub> et, dans certaines limites, le réseau RC.

### 3. Conception du PCB

<p align="center">
  <img src="./media/photos/project/PCB_3d_top.png" alt="Rendu 3D du PCB" width="32%"/>
  <img src="./media/photos/project/PCB_top.png" alt="Couche supérieure du PCB" width="32%"/>
  <img src="./media/photos/project/PCB_bottom.png" alt="Couche inférieure du PCB" width="32%"/>
  <br>
  <em><strong>Figure 4a–4c — Vues de conception du PCB.</strong> À gauche : rendu 3D de la carte personnalisée de 19 × 80 mm. Au centre et à droite : cuivre supérieur et inférieur avec sérigraphie. Le contour suit le châssis interne ; cinq trous de montage de 2 mm sont prévus.</em>
</p>

<details>
<summary><strong>Vues de routage brut et fichiers de fabrication</strong></summary>

<p align="center">
  <img src="./media/photos/project/PCB_raw_top.png" alt="Routage supérieur brut" width="45%"/>
  <img src="./media/photos/project/PCB_raw_bottom.png" alt="Routage inférieur brut" width="45%"/>
  <br>
  <em>Figure 4d–4e — Routage cuivre supérieur et inférieur sans remplissage.</em>
</p>

- Gerber : [`electronics/output/gerber/`](electronics/output/gerber/)
- BOM : [`electronics/output/bom/PCB_Base_BOM.xlsx`](electronics/output/bom/PCB_Base_BOM.xlsx)
- Fichier de placement (pick-and-place) : [`electronics/output/pick_and_place/PCB_BASE.csv`](electronics/output/pick_and_place/PCB_BASE.csv)
- Schéma PDF : [`electronics/PCB_Base.pdf`](electronics/PCB_Base.pdf)
- Source EasyEDA : [`electronics/source/JLC/PCB_Base.eprj2`](electronics/source/JLC/PCB_Base.eprj2)
- Source Altium : [`electronics/source/Altium Designer/`](electronics/source/Altium%20Designer/)

</details>

### 4. Architecture mécanique

<p align="center">
  <img src="./media/figures/wing_drive.png" alt="Entraînement de l'aile et articulation des segments" width="100%"/>
  <br>
  <em><strong>Figure 5 — Entraînement de l'aile et articulation des segments.</strong> (a) Une aile porte trois segments entraînés indépendamment (L, M, T) et trois moteurs CC à cloche avec réducteur ; l'aile opposée est son image miroir, soit six actionneurs au total. (b) Le mécanisme manivelle-culbuteur de l'article de référence : une manivelle en rotation continue entraîne une bielle et un culbuteur. (c) Le prototype réel : chaque moteur est couplé à une vis de transmission (P = 0,4 mm) ; l'écrou se déplace en translation et entraîne la tringlerie du segment, et le pont en H inverse le moteur à chaque demi-cycle. La course de 70° est un objectif de référence, non encore mesurée sur le prototype.</em>
</p>

La conception mécanique utilise trois types de segments par aile — bord d'attaque, médian et bord de fuite — chacun articulé sur le corps et entraîné indépendamment. L'assemblage comprend 14 pièces structurelles imprimables, six types de tringleries et de la visserie M2/M3. La version actuelle est une **tringlerie squelettique** : aucune membrane alaire n'est installée, le mécanisme démontre donc l'articulation et non la fonction aérodynamique.

Le mécanisme manivelle-culbuteur de l'article est conservé comme référence, et non comme une description du mécanisme réel. L'assemblage CAO `final_assembly.SLDASM` fait foi pour la tringlerie réelle ; le dessin de la Figure 5c est l'interprétation du prototype à partir des rendus CAO et des photos de banc.

<p align="center">
  <img src="./media/photos/project/colored_version.png" alt="Rendu de l'assemblage complet" width="70%"/>
  <br>
  <em><strong>Figure 6a — Rendu de l'assemblage complet.</strong> Châssis bilatéral, six moteurs, vis de transmission, tringleries et PCB personnalisé dans l'état d'assemblage final.</em>
</p>

<p align="center">
  <img src="./media/photos/project/top_view.png" alt="Vue de dessus" width="45%"/>
  <img src="./media/photos/project/line_drawing.png" alt="Vue isométrique filaire" width="45%"/>
  <br>
  <em><strong>Figure 6b–6c — Vues mécaniques.</strong> À gauche : vue de dessus montrant le placement des moteurs et le routage des tringleries. À droite : vue isométrique filaire du squelette cinématique.</em>
</p>

<p align="center">
  <img src="./media/photos/project/screw_movement.gif" alt="Animation de la vis de transmission" width="600"/>
  <br>
  <em><strong>Animation 1 — Mouvement de la vis de transmission.</strong> Le moteur fait tourner la vis ; l'écrou mobile avance et entraîne la tringlerie du segment. Le pont en H inverse le moteur à chaque demi-cycle. MP4 : <a href="./media/videos/screw_movement.mp4">screw_movement.mp4</a>.</em>
</p>

### 5. Cinématique de référence

Les quatre panneaux ci-dessous sont reproduits de Qi & Zhang (2020) et servent de référence cinématique et d'analyse des efforts pour ce projet. Ils montrent le mécanisme manivelle-culbuteur, les dimensions de tringlerie, le mécanisme à ciseaux et l'analyse de la jambe/transmission de l'article. Ils **ne représentent pas** le prototype réel ; voir la Figure 5 pour la chaîne à vis du prototype.

<p align="center">
  <img src="./media/photos/reference/figure1.png" alt="Manivelle-culbuteur de référence" width="45%"/>
  <img src="./media/photos/reference/figure2.png" alt="Dimensions de tringlerie de référence" width="45%"/>
  <br>
  <img src="./media/photos/reference/figure3.png" alt="Mécanisme à ciseaux de référence" width="45%"/>
  <img src="./media/photos/reference/figure4.png" alt="Mécanisme de jambe de référence" width="45%"/>
  <br>
  <em><strong>Figure 7a–7d — Cinématique de référence (Qi & Zhang, 2020).</strong> Le mécanisme manivelle-culbuteur, la tringlerie dimensionnée, l'expansion par vis/ciseaux et l'analyse jambe/transmission de l'article. Ces figures sont reproduites à des fins de référence académique ; les droits restent ceux des auteurs et de l'éditeur d'origine. Le PDF de l'article est disponible à <a href="./media/photos/reference/%E4%BB%BF%E7%94%9F%E8%9D%99%E8%9D%A0%E9%A3%9E%E8%A1%8C%E5%99%A8%E7%9A%84%E8%AE%BE%E8%AE%A1%E5%88%B6%E9%80%A0_%E9%BD%90%E6%B4%A5%E6%B5%A9.pdf">media/photos/reference/仿生蝙蝠飞行器的设计制造_齐津浩.pdf</a>.</em>
</p>

---

## Structure du dépôt

```
HSIWU/
├── electronics/                 # Fichiers de conception PCB
│   ├── source/                  #   Projet EasyEDA (.eprj2) + sources Altium
│   └── output/                  #   Gerber, BOM, pick-and-place, schéma PDF
├── mechanical/                  # Modèles CAO 3D (SolidWorks)
│   ├── source/                  #   Fichiers natifs SLDPRT/SLDASM
│   └── output/                  #   STEP (impression 3D), STL (tringleries/découpe laser)
├── docs/                        # Documentation technique
│   ├── en/                      #   Théorie, conception mécanique, guide d'assemblage
│   └── zh-CN/                   #   Documentation en chinois
├── BOM/                         # Nomenclature PCB (.xlsx)
├── media/
│   ├── figures/                 #   Figures redessinées du README (SVG + PNG)
│   ├── photos/                  #   Rendus, vues PCB, figures de référence, photos de test
│   └── videos/                  #   Vidéo de démonstration
├── .github/                     # Fichiers communautaires et modèles d'issue
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CONTRIBUTING.zh-CN.md
├── LICENSE.md
├── README.md
├── README.zh-CN.md
└── README.fr.md
```

---

## Nomenclature (BOM)

La nomenclature complète du PCB se trouve dans [`BOM/PCB_Base_BOM.xlsx`](BOM/PCB_Base_BOM.xlsx) ; le même fichier est exporté dans [`electronics/output/bom/`](electronics/output/bom/). Principaux composants du PCB :

| Réf. | Composant | Boîtier | Qté | Remarques |
|---|---|---|---|---|
| U1–U3 | L293DD013TR | SOP-20 | 3 | Double pont en H ; pilote deux moteurs chacun |
| U4 | MT3608 | SOT-23-6 | 1 | Élévateur 3,7 V → 5,0 V |
| U5 | 74HC04D | SOIC-14 | 1 | Inverseur hexadécimal ; trois portes utilisées |
| U6–U8 | NE555DR | SOIC-8 | 3 | Temporisateurs astables |
| U9 | XH-2A (P2.50) | 2 broches traversantes | 1 | Entrée batterie |
| C1, C2 | 22 µF | 0805 | 2 | Entrée/sortie de l'élévateur |
| C3, C5, C7 | 10 µF | Électrolytique CMS | 3 | Condensateurs de temporisation des 555 |
| C4, C6, C8 | 100 nF | 0805 | 3 | Découplage VCC |
| R1 / R2 | 16 kΩ / 2,2 kΩ | 0805 | 1 / 1 | Diviseur de retour |
| R3, R5, R7 | 10 kΩ | 0805 | 3 | R<sub>B</sub> des 555 |
| R4, R10, R11 | 100 kΩ ajustable | Potentiomètre CMS | 3 | R<sub>A</sub> des 555 |
| R6 | 1 kΩ | 0805 | 1 | Résistance série de la LED |
| D1 | SS34 | SMC | 1 | Redressement de l'élévateur |
| L1 | 10 µH | CMS 7,3 × 6,8 mm | 1 | Inductance de l'élévateur |
| LED1 | Verte | 0805 | 1 | Indicateur de mise sous tension |
| SW2 | SS12D07VG4 | Interrupteur coulissant traversant | 1 | Interrupteur d'alimentation |

**Hors nomenclature PCB (éléments mécaniques/système) :** six moteurs CC à cloche avec réducteur, six vis de transmission (P = 0,4 mm), roulements miniatures, vis et écrous M2/M3, une LiPo 3,7 V, le câblage moteur et une membrane alaire (non installée sur le prototype actuel). Une nomenclature mécanique complète reste à ajouter.

---

## Comment reproduire

<p align="center">
  <img src="./media/figures/replication_workflow.png" alt="Flux de reproduction" width="100%"/>
  <br>
  <em><strong>Figure 8 — Flux de reproduction.</strong> Fabriquer le PCB, assembler la carte CMS, imprimer ou découper la structure, assembler le mécanisme, puis mettre sous tension et régler. Chaque étape possède un point de contrôle mesurable ; ne passez à l'étape suivante qu'après validation du précédent.</em>
</p>

### 1. Électronique

1. Fabriquez la carte à partir de [`electronics/output/gerber/`](electronics/output/gerber/) ou réexportez-la depuis le projet EasyEDA dans [`electronics/source/JLC/`](electronics/source/JLC/).
2. Placez les circuits selon la table des boîtiers : **U1–U3 = L293DD (SOP-20)**, **U6–U8 = NE555DR (SOIC-8)**, **U5 = 74HC04 (SOIC-14)**, **U4 = MT3608 (SOT-23-6)**, **U9 = XH-2A**. Cette correspondance est la référence pour la révision 1.0 ; les anciennes notes d'assemblage qui indiquent U1–U3 comme NE555 et U6–U8 comme L293D sont incorrectes.
3. Avant la mise sous tension, vérifiez l'absence de court-circuit sur le rail 5 V et l'orientation de D1.
4. Alimentez d'abord la carte avec une **alimentation limitée en courant**. Réglez l'entrée à 3,7–3,8 V et la limite basse (par exemple 100 mA). La LED verte doit s'allumer ; le rail 5 V doit indiquer ≈ 4,9–5,0 V.

> **Polarité :** la révision 1.0 n'a pas de protection contre l'inversion de polarité. Vérifiez la polarité de la LiPo avant de la connecter.

### 2. Mécanique

1. Imprimez les 14 pièces structurelles depuis [`mechanical/output/3dp/`](mechanical/output/3dp/) (STEP). Recommandé : couches de 0,2 mm, buse de 0,4 mm, 3 périmètres, remplissage 20–30 %, sans supports.
2. Imprimez les six types de tringleries depuis [`mechanical/source/rods/`](mechanical/source/rods/) (six exemplaires de chaque, soit 36 tringleries) ou découpez-les dans de l'acrylique/contreplaqué de 2–3 mm. Les fichiers STL de [`mechanical/output/laser/`](mechanical/output/laser/) sont des sources géométriques ; les découpeuses laser nécessitent généralement DXF/SVG, convertissez donc les contours avant la découpe.
3. Pressez les roulements miniatures dans leurs logements, puis effectuez un montage à blanc du châssis et des tringleries avant d'installer les moteurs.
4. Montez les six moteurs, fixez les accouplements 2 → 3 mm et les vis de transmission, et vérifiez à la main que chaque tringlerie se déplace librement sur toute sa course.

### 3. Assemblage et câblage

1. Montez le PCB sur les entretoises du support central.
2. Le seul connecteur XH-2A (U9) est l'**entrée batterie**. Les moteurs se connectent aux pastilles M1–M6 de la carte ; vérifiez l'appairage des pastilles sur la sérigraphie avant de souder. Ne suivez pas les anciennes notes décrivant plusieurs connecteurs XH-2A pour les moteurs.
3. Éloignez les fils moteur des vis de transmission et des axes d'articulation ; fixez-les avec de petits clips ou des attaches.
4. Fixez la LiPo sous le support avec du ruban mousse et une sangle.

### 4. Mise sous tension et réglage

1. Placez le mécanisme sur une surface souple et mettez sous tension avec l'alimentation limitée en courant.
2. Vérifiez la LED, le rail 5 V et une onde carrée d'environ 4,8 Hz sur chaque sortie NE555.
3. Vérifiez que chaque canal possède une sortie complémentaire 74HC04.
4. Réglez R4/R10/R11 pour fixer les fréquences des trois canaux. Les canaux sont libres ; il n'y a pas de synchronisation matérielle.
5. Mécanisme à vide, vérifiez que les six moteurs répondent et que chaque segment parcourt toute sa course sans blocage.

---

## Validation au banc

<p align="center">
  <img src="./media/photos/project/test1.JPG" alt="Assemblage au banc" width="32%"/>
  <img src="./media/photos/project/test2.JPG" alt="Test à l'oscilloscope" width="32%"/>
  <img src="./media/photos/project/test3.JPG" alt="Soudure du PCB" width="32%"/>
  <br>
  <em><strong>Figure 9a–9c — Assemblage et test au banc.</strong> À gauche : châssis partiellement assemblé sur une pince « troisième main ». Au centre : oscilloscope Tektronix TDS1001B-SC sur la carte analogique ; l'alimentation indique 3,8 V et 0,05 A. À droite : carte CMS soudée à la main. L'oscilloscope confirme l'oscillation des canaux ; la mesure de courant n'est pas une mesure en charge maximale, et aucune donnée de poussée ou de vol n'est rapportée.</em>
</p>

**Validé au banc :** l'entrée 3,7 V et le rail 5 V, la LED d'alimentation, une onde carrée sur les sorties NE555 cohérente avec le point de conception à ≈ 4,8 Hz, les sorties complémentaires 74HC04 et la réponse des moteurs sur tous les canaux.

**Non encore validés :** l'intégration de la membrane alaire, l'angle de battement, l'envergure, la masse totale, la poussée statique et le vol. Les valeurs de 205 mm / 17,81 g / 70° / 0,16 N de l'article de référence ne sont pas des mesures de ce prototype.

---

## Spécifications de conception

| Paramètre | Ce prototype (révision 1.0) | Référence (Qi & Zhang, 2020) |
|---|---|---|
| Alimentation | LiPo 1S 3,7 V | 3,7 V |
| Rail moteur | 5,0 V par MT3608 (≈ 4,96 V) | — |
| Commande | 3× NE555 + 74HC04 + 3× L293D | — |
| Moteurs | 6× CC à cloche avec réducteur (modèle à définir) | ZWPD006006-26 |
| Canaux indépendants | 3 ; paires symétriques | — |
| Fréquence de battement | point de conception ≈ 4,8 Hz ; oscillation observée au banc | ≈ 10 Hz |
| Période / rapport cyclique | 208 ms / ≈ 67 % | — |
| Angle de battement | objectif 70° ; non mesuré | 70° |
| Envergure | non mesurée | 205 mm |
| Masse totale | non mesurée | 17,81 g |
| Portance | non mesurée | ≈ 0,16 N |
| PCB | 19 × 80 mm, 2 couches | — |
| MCU / firmware | aucun | — |

---

## Limites connues et feuille de route

- **Pas de membrane, pas d'essai en vol.** Le prototype actuel est un mécanisme de battement squelettique. Le matériau de membrane, sa fixation, sa tension et un essai de vol/portance constituent la prochaine étape majeure.
- **Pas de protection contre l'inversion de polarité.** Ajoutez un P-MOSFET ou une diode Schottky en série dans le chemin batterie avant toute utilisation sur le terrain.
- **Entrées flottantes du 74HC04.** Les trois portes inutilisées (4A/5A/6A) ne sont pas connectées en révision 1.0 ; reliez-les à GND ou ajoutez des résistances de tirage.
- **Marge logique NE555–74HC04.** Un NE555 bipolaire à 5 V a une sortie haute d'environ 3,3 V, alors qu'un 74HC04 à 5 V spécifie V<sub>IH</sub> ≈ 3,5 V. Le montage de banc fonctionne, mais la marge est faible ; envisagez un 74HCT04, un NE555 CMOS ou un rail de temporisation plus élevé dans une future révision.
- **Nomenclature mécanique et références.** La nomenclature PCB est complète ; les moteurs, vis de transmission, roulements, visserie et membrane nécessitent encore des références fournisseur et des quantités.
- **Documentation du mécanisme.** Le mécanisme manivelle-culbuteur de référence et la chaîne à vis du prototype doivent être réconciliés avec `final_assembly.SLDASM` ; le dessin actuel est une interprétation du prototype.
- **Données de performance.** Masse, envergure, angle de battement, poussée et vol ne sont pas mesurés. Ajoutez une vidéo du mécanisme complet et un banc de poussée statique avant de revendiquer des performances aérodynamiques.
- **Dérive documentaire.** Les pages `docs/` (théorie et assemblage) contiennent encore des références héritées à 7,35 V/LDO et à des boîtiers/broches erronés ; pour la révision 1.0, utilisez ce README, la Figure 2 et les notes de câblage ci-dessus comme description faisant autorité.

---

## Documentation

- [Théorie de fonctionnement](docs/en/theory_of_operation.md) — alimentation, temporisation NE555, inversion 74HC04, commande L293D.
- [Conception mécanique](docs/en/mechanical_design.md) — cinématique des tringleries, vis de transmission, châssis, fabrication.
- [Guide d'assemblage](docs/en/assembly_guide.md) — soudure, vérifications de mise sous tension, assemblage mécanique, réglage.
- [Documentation chinoise](docs/zh-CN/index.md) — théorie, conception mécanique, guide d'assemblage.
- [CHANGELOG](CHANGELOG.md) — historique des versions.
- [CONTRIBUTING](CONTRIBUTING.md) — guide de contribution.
- **Sources des figures redessinées (SVG) :** [Figure 1](media/figures/system_overview.svg) · [Figure 2](media/figures/electronics_architecture.svg) · [Figure 3](media/figures/signal_timing.svg) · [Figure 5](media/figures/wing_drive.svg) · [Figure 8](media/figures/replication_workflow.svg).

> Les figures redessinées dans `media/figures/` sont des SVG modifiables avec des aperçus PNG de 2400 px. Le texte SVG est actif (Helvetica/Arial) et la source vectorielle peut être éditée dans Illustrator, Inkscape ou draw.io. Les figures elles-mêmes sont en anglais ; la documentation technique est en anglais et en chinois.

---

## Licence

Distribué sous [licence MIT](LICENSE.md). La licence MIT couvre les fichiers originaux de ce dépôt. Elle ne couvre **pas** l'article de référence, ses figures, ni l'image du personnage Hsi Wu ; ces éléments restent la propriété de leurs ayants droit et sont inclus à titre de référence académique/nominative. Si vous réutilisez la conception, un remerciement est apprécié mais non requis.

---

## Remerciements

- **Travail de référence** — Qi Jinhao et Zhang Weiping, « Design and Manufacture of Bionic Bat Aircraft », *Machine Design and Research*, vol. 36, n° 5 (2020), p. 38–43. L'article fournit la cinématique du vol des chauves-souris, le mécanisme à quatre barres, le mécanisme à ciseaux et la validation du prototype qui encadrent ce projet.
- **Inspiration du nom** — Hsi Wu (西木), le démon du ciel de *Jackie Chan Adventures*.
- **Outils** — SolidWorks, EasyEDA/LCEDA, Altium Designer, Tektronix TDS1001B-SC.
- **Inspiration** — FESTO BionicOpter, Bat Bot B2 (Caltech/UIUC) et la littérature de biomécanique du vol des chauves-souris (Swartz et al., Tian et al., Wolf et al.).
