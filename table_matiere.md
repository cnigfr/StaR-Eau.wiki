
> [!CAUTION]
> les pages de ce wiki n'ont pas fait l'objet de validation en commission, elles sont ici servies pour exemple et réflexions lors des saisies d'essais

:-1: = pas fait

# tables principales (mères)
table qui alimente les autres tables

* [Gestion des dimensions](https://github.com/cnigfr/Reseaux-eaux/wiki/dimensions)
    * Forme
    * unité
    * exemple de prise de dimension
    
* [données générales](https://github.com/cnigfr/Reseaux-eaux/wiki/donnee_generale)
    * Champs fictif
    * Gestion des dates
    * localisation
    * Maitre d'ouvrage, exploitant et entreprise
    * Origine création ou mise à jour
    
* [noeud_reseau(élément ponctuel)](noeud_reseau)

* [canalisation (élément linéaire)](canalisation)
	* noeud amont noeud aval
	* materiau ([voir page dédiée](https://github.com/cnigfr/Reseaux-eaux/wiki/materiau))
	* mode de circulation
	* type de pose
	* raison de pose
	* diamètre équivalent
	* revêtement interieur
	
* [emprise (élément surfacique)](emprise)
	* visible
	* relation entre emprise et noeuds
	
# [Materiau](https://github.com/cnigfr/Reseaux-eaux/wiki/materiau)

* colonne Stardt
* colonne ref13508
* colonne catégorie

---

# tables communes
tables communes ou partagées entre AEP et ASS
* [ass_/aep_/affleurant](affleurant)
    * type
    
* [ass_/aep_/genie civil](genie_civil)
    * niveau des ouvrages
    
* [ass_/aep_/protection_mecanique](protection_mecanique)
	* type
    * table liaison avec canalisation
    
* [ass_/aep_/perimetre_gestion](périmètre-de-gestion)
    * type
    * accès et sûreté
    
* [pluviometre](pluviometre)
    * référence Météo France
    
* [piezometre](piezometre)
    * référence BSS
    
* [point_geolocalisation](point_geolocalisation)
    * mode de lever
---
# tables assainissement
tables spécifiques à l'assainissement (eaux usées et pluviales)
* [ass_canalisation](ass_canalisation)
    * saisie
    * fonction dans le réseau
    * visitable
    * bassin de collecte
    * référence ouvrage aval

* [ass_regard](ass_regard)
    * type
    * position (axial, déporté...)
    * type de descente
    
* [ass_pompage](ass_pompage) :-1:
    * fonction
    * débits
    
* [ass_pretraitement](ass_pretraitement) :-1:
    * type
    * capacité
    
* [ass_traitement](ass_traitement) :-1:
    * code ouvrage SANDRE
    * technologie
    
* [ass_exutoire](ass_exutoire) :-1:
    * destination
    * code Topage
    
* [ass_piece et piece hors topo](ass_piece) :-1:
    * type
    * topologique ou pas
    
* [ass_chambre_depollution](ass_chambre_depollution) :-1:
    * type
    
* [ass_ouvrage_special](ass_ouvrage_special) :-1:
    * type d'ouvrage
    * réprésentation
    
* [ass_bassin](ass_bassin) :-1:
    * type
    * fonction
    * structure
    
* [ass_equipement](ass_equipement) :-1:
    * type
    * fonction
    
* [ass_point_mesure](ass_point_mesure) :-1:
    * code SANDRE
    * identifiant SANDRE
    
* [engouffrement](engouffrement) :-1:
    * ponctuel
    * linéaire
    * surfacique

# branchement Assainissement

* [ass_canalisation_branchement](ass_canalisation_branchement)
    * saisie

* [ass_point_collecte](ass_point_collecte)
    * type de point
    * type d'usager
    * référence

* [ass_raccord_branchement](ass_raccord_branchement) :-1:
    * type de raccord
    * référence à la canalisation

---
# tables eau potable :-1:
tables spécifiques à l'eau potable
* ça vient...

# branchement Eau Potable :-1:

# autres tables :-1:
tables de mise en relation
* bientôt
