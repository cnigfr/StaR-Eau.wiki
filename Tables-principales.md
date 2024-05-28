Quelques conseils ou iade à la saisie pour les données générales des champs communs à toutes les tables.

> [!CAUTION]
> les pages de ce wiki n'ont pas fait l'objet de validation en commission, elles sont ici servies pour exemple et réflexions lors des saisies d'essais

* [Champs fictif](#champs-fictif)
* [Gestion des dimensions](#gestion-des-dimensions)
    * [Forme ([com_forme.csv](https://github.com/cnigfr/Reseaux-eaux/blob/main/Standard%20StaR-Eau/listes%20valeurs/liste_complete/com_forme.csv))](#forme-([com_forme.csv](https//github.com/cnigfr/reseaux-eaux/blob/main/standard%20star-eau/listes%20valeurs/liste_complete/com_forme.csv)))
    * [unité ([com_unite.csv](https://github.com/cnigfr/Reseaux-eaux/blob/main/Standard%20StaR-Eau/listes%20valeurs/liste_complete/com_unite.csv))](#unité-([com_unite.csv](https//github.com/cnigfr/reseaux-eaux/blob/main/standard%20star-eau/listes%20valeurs/liste_complete/com_unite.csv)))
    * [exemple de prise de dimension](#exemple-de-prise-de-dimension)
* [Gestion des dates](#gestion-des-dates)
* [localisation](#localisation)
* [Maitre d'ouvrage, exploitant et entreprise](#maitre-d'ouvrage,-exploitant-et-entreprise)
* [Origine création ou mise à jour](#origine-création-ou-mise-à-jour)

<!-- table of contents created by Adrian Bonnet, see https://Relex12.github.io/Markdown-Table-of-Contents for more -->

---
# Champs fictif
Ce champs présent dans toutes les tables permet d'établir si l'élèment est fictif ou virtuel. Cela peut êtrele cas pour un cheminement complexe de canalisation dans une installation, mais dont la représentation est symbolique et permet la continuité hydraulique.

---
# Gestion des dimensions

## Forme ([com_forme.csv](https://github.com/cnigfr/Reseaux-eaux/blob/main/Standard%20StaR-Eau/listes%20valeurs/liste_complete/com_forme.csv))
les formes sont

![forme](https://github.com/cnigfr/Reseaux-eaux/blob/main/Documentation/image_documentation/modele/com_forme.png)

## unité ([com_unite.csv](https://github.com/cnigfr/Reseaux-eaux/blob/main/Standard%20StaR-Eau/listes%20valeurs/liste_complete/com_unite.csv))
les unités s'appliquent pour les 6 champs de dimension, exemple : si vous indiquez 'mm' toutes les dimensions doivent être en mm

## exemple de prise de dimension

Ceci est proposé à titre d'exemple

![prise dimension](https://github.com/cnigfr/Reseaux-eaux/blob/main/Documentation/image_documentation/modele/prise_dimension_canalisation.png)
![prise dimension](https://github.com/cnigfr/Reseaux-eaux/blob/main/Documentation/image_documentation/modele/dimension_regards_rond.png)

---

# Gestion des dates
![gestion des dates](https://github.com/cnigfr/Reseaux-eaux/blob/main/Documentation/image_documentation/modele/gestion%20des%20dates.png)

---
# localisation
Ce champs, volontairement large, permet de stocker une information de localisation, il est conseillé de saisir le nom de la rue, une adresse, ou un code rivoli... Cela peut aussi être une information complémentaire pour certains élèmentstype : en façade, sous trottoir...

---
# Maitre d'ouvrage, exploitant et entreprise
Il vous appartient de dresser vos propres listes. Il est toutefois conseillé d'utiliser le **code siren ou siret** pour un tracé plus précis.

Avec le code SIREN ou SIRET, vous pouvez interoger directement la [base SIRENE de l'INSEE](https://www.sirene.fr/sirene/public/recherche) en bénéficiant des informations depuis 1973. Le siret sera plus précis, notamment pour les entreprises.

exemple :
- 242600314 - identifie Brest Métropole
- 24290031400087 - identifie précisement le service assainissement de Brest Métropole
- 24290031400095 - identifie précisement le service d'eau de Brest Métropole

La base est, de plus, téléchargeable pour constituer une liste de valeurs.

---
# Origine création ou mise à jour
Cette liste est en discussion
Elle a été établit sur 2 critères : source de la donnée et méthode de collecte et suivant 3 critères : fiable, peu fiable, non fiable ou inexistant(e)

code | valeurs | description | source | collecte
 --- | --- | --- | --- | ---
recolt_certifie | récolement certifié | Récolement certifié – géomètre | source fiable | collecte fiable
recolt_ancien | Récolement ancien | Récolement sans lever topo ou ancien | source fiable | collecte peu fiable
projet_certifie | Projet vérifié ou certifié | Plan ou projet -réalisé et vérifié | source peu fiable | collecte fiable
plan_realisation | Plan réalisation | Récolement, plan, projet vérifié mais non lever | source fiable | collecte non fiable ou inexistante
croquis_certifie | Croquis vérifié | Croquis/mémoire – fait immédiatement et vérifié | source non fiable ou inexistante | collecte fiable
plan_non_verifie | Plan non vérifié | Plan ou projet non vérifié ou connu | source peu fiable | collecte non fiable ou inexistante
croquis | Croquis | Croquis/mémoire – à postériori | source non fiable ou inexistante | collecte peu fiable
non_fiable | Source non vérifiée | Source inconnue et non vérifiée | source non fiable ou inexistante | collecte non fiable ou inexistante
