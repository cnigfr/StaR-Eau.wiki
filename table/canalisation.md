`Principale` `table canalisation`

> [!CAUTION]
> les pages de ce wiki n'ont pas fait l'objet de validation en commission, elles sont ici servies pour exemple et réflexions lors des saisies d'essais

Table mère des autres tables linéaires. Elle a gardé son nom du RAEPA V1.

> [!WARNING] > **NE PAS INSCRIRE D’ÉLÉMENTS DIRECTEMENT DEDANS**

Cette table n'a pas vocation à être chargée dans les projets.

Elle comprend les champs communs à toutes les canalisations.

# noeud initial et noeud terminal

Ces champs doivent comporter l'identifiant unique noeud_reseau, ceci permet de vérifier la topologie et permettre sa reconstruction si nécessaire.

# materiau

Voir la [page dédiée](materiau)

# [mode de circulation](https://github.com/cnigfr/Reseaux-eaux/blob/main/Standard%20StaR-Eau/listes%20valeurs/liste_complete/com_mode_circulation.csv)

Le mode de circulation détermine si la conduite est gravitaire, sous-pression, sous vide.

Dans tous les cas, le mode gravitaire est un déplacement des masses liquides uniquement par la force de la gravité, sans utiliser de machines pour mettre l’eau en pression.

Ceci s'applique au conduite d'eau potable et d'assainissement.

# [type de pose](https://github.com/cnigfr/Reseaux-eaux/blob/main/Standard%20StaR-Eau/listes%20valeurs/liste_complete/com_type_pose.csv)

La liste proposée est issue de France Sans Tranchée Technologies [FSTT](https://www.fstt.org/le-sans-tranchee/#18e031320a5ef347c), à laquelle a été ajouté le type de pose en tranchée ouverte.

Elle recoupe aussi bien les travaux de pose de réseaux neufs, que les travaux de réhabilitation.

# [raison de pose](https://github.com/cnigfr/Reseaux-eaux/blob/main/Standard%20StaR-Eau/listes%20valeurs/liste_complete/com_raison_pose.csv)

La raison de pose est comme son nom l'indique le pourquoi de la pose. Ceci est important pour le calcul des indicateurs et permet de différencier les extensions de réseaux de la réhabilitation ou renouvellement.

# diamètre équivalent

Ce diamètre équivalent ou nominale permet de ficxer une seule dimension de conduite, de manière courante et pour faciliter la compréhension, l'exploitation ou le dimensionnement. Ainsi, ici peuvent indiqué indifferement le diametre interieur ou exterieur : on parlera d'un 400 béton ou d'un 200 PVC....

Ce champs sert aussi pour la modelisation ou les calculs, notamment dans le cas d'ovoïde, ou le diametre équivalent sera le diametre d'une section circulaire équivalente.

> à titre d'exemple ([source](https://travaux-publics.blogspot.com/2012/03/correspondance-des-sections-ovoide_09.html))

| Norme | Diamètre équivalent (mm) |
| :---- | :----------------------- |
| T 100 | 798                      |
| T 130 | 1027                     |
| T 150 | 1161                     |
| T 180 | 1392                     |
| T 200 | 1547                     |

# [revêtement interieur](https://github.com/cnigfr/Reseaux-eaux/blob/main/Standard%20StaR-Eau/listes%20valeurs/liste_complete/com_revetement_interieur.csv)

Le revêtement interieur correspond soit :

- au revêtement d'un tuyau neuf ayant une couche interieure. Exemple : tuyaux fonte avec revêtement mortier de ciment
- au revêtement après réhabilitation par technique sans tranchée. Exemple : epoxy après chemisage
