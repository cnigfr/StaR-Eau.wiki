> [!CAUTION]
> les pages de ce wiki n'ont pas fait l'objet de validation en commission, elles sont ici servies pour exemple et réflexions lors des saisies d'essais

<!-- TOC -->

### sommaire

- [tables principales (mères)](#tables-principales-mères)
- [tables communes](#tables-communes)
- [Matériau](#matériau)
- [tables assainissement](#tables-assainissement)
- [branchement Assainissement](#branchement-assainissement)
- [tables eau potable :-1:](#tables-eau-potable--1)
- [branchement Eau Potable :-1:](#branchement-eau-potable--1)
- [autres tables :-1:](#autres-tables--1)
  <!-- /TOC -->
  :-1: = pas fait

# tables principales (mères)
<div style="text-align: right"> <a href="https://github.com/cnigfr/Reseaux-eaux/wiki/table_matiere#sommaire">haut</a></div>

table qui alimente les autres tables

- [Gestion des dimensions](https://github.com/cnigfr/Reseaux-eaux/wiki/dimensions)
  - Forme
  - unité
  - exemple de prise de dimension
- [données générales](https://github.com/cnigfr/Reseaux-eaux/wiki/donnee_generale)
  - Champs fictif
  - Gestion des dates
  - localisation
  - Maitre d'ouvrage, exploitant et entreprise
  - Origine création ou mise à jour
- [noeud_reseau(élément ponctuel)](noeud_reseau)

- [canalisation (élément linéaire)](canalisation)
  - noeud amont noeud aval
  - materiau ([voir page dédiée](https://github.com/cnigfr/Reseaux-eaux/wiki/materiau))
  - mode de circulation
  - type de pose
  - raison de pose
  - diamètre équivalent
  - revêtement interieur
- [emprise (élément surfacique)](emprise)
  - visible
  - relation entre emprise et noeuds

---

# tables communes

<div style="text-align: right"> <a href="https://github.com/cnigfr/Reseaux-eaux/wiki/table_matiere#sommaire">haut</a></div>

tables communes ou partagées entre AEP et ASS

- [ass*/aep*/affleurant](affleurant)
  - type
- [ass*/aep*/genie civil](genie_civil)
  - niveau des ouvrages
- [ass*/aep*/protection_mecanique](protection_mecanique)
  - type
    - table liaison avec canalisation
- [ass*/aep*/perimetre_gestion](périmètre-de-gestion)
  - type
  - accès et sûreté
- [pluviometre](pluviometre)
  - référence Météo France
- [piezometre](piezometre)
  - référence BSS
- [point_geolocalisation](point_geolocalisation)
  - mode de lever

---

# Matériau

<div style="text-align: right"> <a href="https://github.com/cnigfr/Reseaux-eaux/wiki/table_matiere#sommaire">haut</a></div>

[page dédiée au matériau](https://github.com/cnigfr/Reseaux-eaux/wiki/materiau)

- colonne Stardt
- colonne ref13508
- colonne catégorie

---

# tables assainissement

<div style="text-align: right"> <a href="https://github.com/cnigfr/Reseaux-eaux/wiki/table_matiere#sommaire">haut</a></div>

tables spécifiques à l'assainissement (eaux usées et pluviales)

- [ass_canalisation](ass_canalisation)

  - saisie
  - fonction dans le réseau
  - visitable
  - bassin de collecte
  - référence ouvrage aval

- [ass_regard](ass_regard)
  - type
  - position (axial, déporté...)
  - type de descente
- [ass_pompage](ass_pompage)
  - fonction
  - débits
- [ass_pretraitement](ass_pretraitement)
  - type
  - capacité / volume
- [ass_traitement](ass_traitement)
  - code ouvrage SANDRE
  - technologie
- [ass_exutoire](ass_exutoire)
  - destination
  - code Topage
- [ass_piece et piece hors topo](ass_piece)
  - type
  - topologique ou pas
- [ass_chambre_depollution](ass_chambre_depollution)
  - type
- [ass_ouvrage_special](ass_ouvrage_special)
  - type d'ouvrage
  - réprésentation
- [ass_bassin](ass_bassin)
  - type
  - fonction
  - structure
- [ass_equipement](ass_equipement) :-1:
  - type
  - fonction
- [ass_point_mesure](ass_point_mesure) :-1:
  - code SANDRE
  - identifiant SANDRE
- [engouffrement](engouffrement) :-1:
  - ponctuel
  - linéaire
  - surfacique

# branchement Assainissement

<div style="text-align: right"> <a href="https://github.com/cnigfr/Reseaux-eaux/wiki/table_matiere#sommaire">haut</a></div>

- [ass_canalisation_branchement](ass_canalisation_branchement)

  - saisie

- [ass_point_collecte](ass_point_collecte)

  - type de point
  - type d'usager
  - référence

- [ass_raccord_branchement](ass_raccord_branchement)
  - type de raccord
  - référence à la canalisation

---

# tables eau potable :-1:

<div style="text-align: right"> <a href="https://github.com/cnigfr/Reseaux-eaux/wiki/table_matiere#sommaire">haut</a></div>

tables spécifiques à l'eau potable

- ça vient...

# branchement Eau Potable :-1:

<div style="text-align: right"> <a href="https://github.com/cnigfr/Reseaux-eaux/wiki/table_matiere#sommaire">haut</a></div>

# autres tables :-1:

<div style="text-align: right"> <a href="https://github.com/cnigfr/Reseaux-eaux/wiki/table_matiere#sommaire">haut</a></div>

tables de mise en relation

- bientôt
