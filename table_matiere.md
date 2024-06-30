
> [!CAUTION]
> les pages de ce wiki n'ont pas fait l'objet de validation en commission, elles sont ici servies pour exemple et réflexions lors des saisies d'essais

# tables principales (mères)
table qui alimente les autres tables

* [Gestion des dimensions](https://github.com/cnigfr/Reseaux-eaux/wiki/dimensions)
    * [Forme](https://github.com/cnigfr/Reseaux-eaux/wiki/dimensions#forme-com_formecsv)
    * [unité](https://github.com/cnigfr/Reseaux-eaux/wiki/dimensions#unit%C3%A9-com_unitecsv)
    * [exemple de prise de dimension](https://github.com/cnigfr/Reseaux-eaux/wiki/dimensions#exemple-de-prise-de-dimension)

* [données générales](https://github.com/cnigfr/Reseaux-eaux/wiki/donnee_generale)
    * [Champs fictif](https://github.com/cnigfr/Reseaux-eaux/wiki/donnee_generale#champs-fictif)
    * [Gestion des dates](https://github.com/cnigfr/Reseaux-eaux/wiki/donnee_generale#gestion-des-dates)
    * [localisation](https://github.com/cnigfr/Reseaux-eaux/wiki/donnee_generale#localisation)
    * [Maitre d'ouvrage, exploitant et entreprise](https://github.com/cnigfr/Reseaux-eaux/wiki/donnee_generale#maitre-douvrage-exploitant-et-entreprise)
    * [Origine création ou mise à jour](https://github.com/cnigfr/Reseaux-eaux/wiki/donnee_generale#origine-création-ou-mise-à-jour)
    
* [noeud_reseau(élément ponctuel)](noeud_reseau)

* [canalisation (élément linéaire)](canalisation)
	* noeud amont noeud aval
	* materiau ([voir page dédiée](https://github.com/cnigfr/Reseaux-eaux/wiki/materiau)
	
* [emprise (élément surfacique)](emprise)

# tables communes
tables communes ou partagées entre AEP et ASS
* [ass_/aep_/affleurant](affleurant)
    * type
* [ass_/aep_/genie civil](genie_civil)
    * niveau des ouvrages
* [ass_/aep_/protection_mecanique](protection_mecanique)
    * table liaison avec canalisation
* [ass_/aep_/perimetre_gestion](perimetre_gestion)
    * type
    * accès et sûreté
* [pluviometre](pluviometre)
    * référence Météo France
* [piezometre](piezometre)
    * référence BSS
* [point_geolocalisation](point_geolocalisation)
    * mode de lever

# tables assainissement
tables spécifiques à l'assainissement (eaux usées et pluviales)
* [ass_canalisation](ass_canalisation)
    * fonction dans le réseau
    * visitable
    * bassin de collecte
    * référence ouvrage aval
* [ass_regard](ass_regard)
    * type
    * position (axial, déporté...)
    * type de descente
* [ass_pompage](ass_pompage)
    * fonction
    * débits
* [ass_pretraitement](ass_pretraitement)
    * type
    * capacité
* [ass_traitement](ass_traitement)
    * code ouvrage SANDRE
    * technologie
* [ass_exutoire](ass_exutoire)
    * destination
    * code Topage
* [ass_piece et piece hors topo](ass_piece)
    * type
    * topologique ou pas
* [ass_chambre_depollution](ass_chambre_depollution)
    * type
* [ass_ouvrage_special](ass_ouvrage_special)
    * type d'ouvrage
    * réprésentation
* [ass_bassin](ass_bassin)
    * type
    * fonction
    * structure
* [ass_equipement](ass_equipement)
    * type
    * fonction
* [ass_point_mesure](ass_point_mesure)
    * code SANDRE
    * identifiant SANDRE
* [engouffrement](engouffrement)
    * ponctuel
    * linéaire
    * surfacique


# tables eau potable
tables spécifiques à l'eau potable
* ça vient...

# autres tables
tables de mise en relation
* bientôt
