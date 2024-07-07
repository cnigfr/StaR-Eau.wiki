`ASS` `ass_canalisation_branchement` :link: `canalisation`

# Saisie des branchements

La partie branchement a été séparé du réseau principal, car le groupe de travail a considéré que la topologie serait trop complexe à gérer en incluant les branchements.

Cependant, chaque branchement commence et fini par un noeud. en assainissement, ceux-ci sont représenté par un [point de collecte](ass_point_collecte) et une [pièce de raccord](ass_raccord_branchement) sur la conduite principale.

La saisie se fera, si possible, dans le sens d'écoulement.

Il convient, comme pour toutes canalisations de poser d'abord les objets ponctuels, avant de tracer. Le tracé se fera, si possible, en un seul vecteur, ceci afin de faciliter le comptage(1) et de garder une logique "topologique" pour chaque branchement.



(1)Une requête du type

`SELECT COUNT(*) FROM ass_canalisation_branchement WHERE etat_service ="en_service";`

permet de compter le nombre de branchement cartographié en service.