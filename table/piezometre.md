`Commune` `piezometre` `table indépendante`

# référence BSS

La référence vient du BRGM, est de type : 
* BSS000VHWC

ou

* 02761X0032/PZ.

Ceci permet l'accès aux fiches, par exemple :
* dossier infoterre
	* http://ficheinfoterre.brgm.fr/InfoterreFiche/ficheBss.action?id=BSS000VHWC

* fiche ADES
	* https://ades.eaufrance.fr/Fiche/PtEau?Code=02761X0032/PZ

* ou au mesure de nappe
	* https://ades.eaufrance.fr/Fiche/PtEau?Code=02761X0032/PZ#mesures

***

> astuce

Une action QGIS peut être créer pour ouvrir automatiquement ces fiches grâce au lien du type : 

`https://ades.eaufrance.fr/Fiche/PtEau?Code=[%ref_bss%] si du type 02761X0032/PZ`

`http://ficheinfoterre.brgm.fr/InfoterreFiche/ficheBss.action?id=[%ref_bss%] si du type BSS000VHWC`
