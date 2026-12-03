# WoundTiLS-MG — Wound Tissue Longitudinal Segmentation Dataset (Madagascar)

**WoundTiLS-MG** *(Wound Tissue Longitudinal Segmentation — Madagascar ; précédemment désigné sous le nom interne `WOUND_CHU` / `CHU_WOUND`)* est un jeu de données clinique longitudinal de photographies de plaies et de masques de segmentation binaire et multi-classes (tissus), collecté au **CHU Tambohobe, Fianarantsoa, Madagascar** (Afrique subsaharienne).

---

## Structure de l'archive

```text
WoundTiLS-MG/
├── readme.md                  # Documentation du jeu de données
├── LICENSE.md                 # Licence CC BY-NC 4.0
├── metadata.csv               # Métadonnées cliniques anonymisées (788 lignes)
├── cv_fold.csv                # Stratification 5-folds par plaie/patient (788 lignes)
├── dataset_statistics.png     # Visualisation des statistiques descriptives
├── images/                    # 788 photographies cliniques anonymisées (.jpg, sans EXIF)
├── masks-binary/              # 788 masques binaires de la plaie (.png)
├── masks-binary-rgb/          # 788 masques binaires en rendu RGB (.png)
├── masks-tissus/              # 788 masques de segmentation tissulaire, valeurs 0–4 (.png)
└── masks-tissus-rgb/          # 788 masques tissulaires en rendu RGB (.png)
```

---

## Statistiques descriptives

![Statistiques du Dataset](dataset_statistics.png)

- **Nombre total d'images** : 788
- **Nombre de plaies uniques** : 101 (suivi longitudinal)

### Répartition par étiologie (4 classes)
- **Classe 1** (Brûlure / `Brulure`) : 234 images
- **Classe 2** (Diabétique / `Diabétique`) : 24 images
- **Classe 3** (Infection / `Infection`) : 108 images
- **Classe 4** (Traumatisme / `Traumatisme`) : 422 images

### Répartition démographique
- **Sexe** : Masculin (`Masculin`) : 570 images ; Féminin (`Feminin`) : 218 images
- **Âge** : moyenne **43,0 ans** (min : 6 ans, max : 95 ans)

---

## Nomenclature des fichiers et métadonnées

### Nomenclature des fichiers
Les fichiers d'images et de masques sont nommés selon le format :
`{wound_id}-{day}-{etiology_code}-{order}.ext`

**Codes étiologiques (`etiology_code`) :**
- `1` : Brûlure (`Brulure`)
- `2` : Diabétique (`Diabétique`)
- `3` : Infection (`Infection`)
- `4` : Traumatisme (`Traumatisme`)

### Colonnes de `metadata.csv`
| Colonne | Description |
| :--- | :--- |
| `filename` | Nom du fichier image (ex. `002-000-1-1.jpg`) |
| `wound_id` | Identifiant anonyme unique de la plaie |
| `day` | Jour de suivi longitudinal |
| `order` | Numéro d'ordre du cliché lors de la visite |
| `product` | Produit de pansement / traitement appliqué |
| `type` | Libellé de l'étiologie (`Brulure`, `Diabétique`, `Infection`, `Traumatisme`) |
| `sexe` | Sexe du patient (`Masculin`, `Feminin`) |
| `age` | Âge du patient (en années) |
| `etiology_code` | Code numérique de l'étiologie (`1` à `4`) |

### Colonnes de `cv_fold.csv`
| Colonne | Description |
| :--- | :--- |
| `filename` | Nom du fichier image correspondant à `images/` |
| `fold` | Numéro de pli de validation croisée (`0` à `4`) |

---

## Classes de segmentation (Masques tissus)

Les masques de tissus (`masks-tissus/`) utilisent les valeurs de pixels suivantes :
- `0` : Background (hors plaie)
- `1` : Nécrotique (*Necrotic*)
- `2` : Atone / fibrine (*Slough / Fibrin*)
- `3` : Bourgeonnante / granulation (*Granulation*)
- `4` : Épithéliale (*Epithelial*)

### Statistiques de segmentation (788 images)
- **Background** (Classe 0) : présent dans 788 images (86,97 % des pixels)
- **Nécrotique** (Classe 1) : présente dans 182 images (0,64 % des pixels)
- **Atone** (Classe 2) : présente dans 463 images (5,05 % des pixels)
- **Bourgeonnante** (Classe 3) : présente dans 316 images (2,58 % des pixels)
- **Épithéliale** (Classe 4) : présente dans 438 images (4,75 % des pixels)

| Classe | Nom | Nb images | % images |
| :---: | :--- | :---: | :---: |
| 1 | Nécrotique | 182 | 23,1 % |
| 2 | Atone | 463 | 58,8 % |
| 3 | Bourgeonnante | 316 | 40,1 % |
| 4 | Épithéliale | 438 | 55,6 % |

Nombre moyen de classes tissulaires par image : **1,78**

| Nb classes tissulaires | Nb images | % images |
| :---: | :---: | :---: |
| 1 | 358 | 45,4 % |
| 2 | 271 | 34,4 % |
| 3 | 137 | 17,4 % |
| 4 | 22 | 2,8 % |

---

## Validation croisée pré-stratifiée (5-Folds)

Le dataset est pré-stratifié en 5 plis (`cv_fold.csv`) via une **stratification multi-label** prenant en compte les étiologies et la répartition volumique des tissus de chaque plaie. **Séparation stricte au niveau plaie/patient** : les images d'une même plaie ne chevauchent jamais plusieurs plis.

### Profils de stratification du jeu de données WoundTiLS-MG

| Profil dominant | Nb. plaies | Nb. images | % images |
| :--- | :---: | :---: | :---: |
| Atone_4 | 11 | 134 | 17,01 % |
| Atone_3 | 13 | 96 | 12,18 % |
| Granulation_3 | 12 | 83 | 10,53 % |
| Épithélial_4 | 7 | 77 | 9,77 % |
| Épithélial_1 | 11 | 70 | 8,88 % |
| Épithélial_3 | 9 | 63 | 7,99 % |
| Épithélial_2 | 8 | 61 | 7,74 % |
| Atone_2 | 9 | 58 | 7,36 % |
| Granulation_4 | 6 | 53 | 6,73 % |
| Granulation_2 | 5 | 34 | 4,31 % |
| Atone_1 | 5 | 25 | 3,17 % |
| Nécrotique_2 | 3 | 20 | 2,54 % |
| Nécrotique_4 | 1 | 8 | 1,02 % |
| Nécrotique_3 | 1 | 6 | 0,76 % |
| **TOTAL** | **101** | **788** | **100 %** |

*Note : le profil « Atone_4 » signifie que le tissu atone est le tissu dominant et que 4 classes tissulaires distinctes sont observées dans les images de cette plaie.*

### Répartition par pli
- **Fold 0** : 20 plaies uniques, 127 images
  - Nécrotique : 10 plaies (0,90 % au total | 6,54 % des tissus hors background)
  - Atone : 16 plaies (5,68 % au total | 41,04 % des tissus hors background)
  - Bourgeonnante : 13 plaies (2,85 % au total | 20,63 % des tissus hors background)
  - Épithéliale : 16 plaies (4,40 % au total | 31,79 % des tissus hors background)
- **Fold 1** : 20 plaies uniques, 155 images
  - Nécrotique : 9 plaies (0,55 % au total | 4,04 % des tissus hors background)
  - Atone : 16 plaies (5,10 % au total | 37,43 % des tissus hors background)
  - Bourgeonnante : 13 plaies (3,60 % au total | 26,44 % des tissus hors background)
  - Épithéliale : 17 plaies (4,37 % au total | 32,09 % des tissus hors background)
- **Fold 2** : 22 plaies uniques, 173 images
  - Nécrotique : 9 plaies (0,57 % au total | 4,48 % des tissus hors background)
  - Atone : 15 plaies (2,75 % au total | 21,67 % des tissus hors background)
  - Bourgeonnante : 13 plaies (2,34 % au total | 18,41 % des tissus hors background)
  - Épithéliale : 16 plaies (7,05 % au total | 55,44 % des tissus hors background)
- **Fold 3** : 19 plaies uniques, 157 images
  - Nécrotique : 9 plaies (0,35 % au total | 3,06 % des tissus hors background)
  - Atone : 16 plaies (3,33 % au total | 29,46 % des tissus hors background)
  - Bourgeonnante : 13 plaies (3,04 % au total | 26,85 % des tissus hors background)
  - Épithéliale : 16 plaies (4,59 % au total | 40,62 % des tissus hors background)
- **Fold 4** : 20 plaies uniques, 176 images
  - Nécrotique : 9 plaies (0,86 % au total | 6,27 % des tissus hors background)
  - Atone : 16 plaies (8,35 % au total | 60,67 % des tissus hors background)
  - Bourgeonnante : 12 plaies (1,32 % au total | 9,62 % des tissus hors background)
  - Épithéliale : 17 plaies (3,23 % au total | 23,45 % des tissus hors background)

---

## Éthique et confidentialité

- **Approbation éthique** : Comité d'Éthique de la Recherche **CER/FMF ; IRB00012051/FWA00034789** (CHU Tambohobe, Fianarantsoa, Madagascar), avis favorable en date du **02 février 2023**.
- **Consentement éclairé** : le consentement éclairé des patients — et des parents ou tuteurs légaux pour les patients mineurs — a été obtenu pour l'ensemble des photographies cliniques.
- **Anonymisation** : toutes les images et métadonnées tabulaires sont systématiquement anonymisées (aucun identifiant nominatif, visages et zones corporelles identifiantes exclus, absence de métadonnées EXIF/GPS dans les fichiers `.jpg`).

---

## Accès, extrait public et licence

- **Accès au jeu complet** : diffusé en accès restreint (*Restricted Access*) sur Zenodo exclusivement pour la recherche académique et scientifique non commerciale, sur demande motivée soumise à un accord de partage de données (*Data Sharing Agreement*). Toute redistribution ou tentative de ré-identification est interdite.
- **Extrait public** : un extrait public de 101 paires image/masque (1 image par plaie, visite médiane) est accessible sur GitHub : https://github.com/petermich29/WoundTiLS-MG
- **Licence** : [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/) — voir [LICENSE.md](LICENSE.md).
