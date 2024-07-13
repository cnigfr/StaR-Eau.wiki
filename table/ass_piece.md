`ASS` `ass_piece` :link: `noeud_reseau`

`ASS` `ass_piece_hors_topo` `indépendante`

# type

Les pièces sont tous les éléments de liaison entre les canalisations ou les ouvrages. Ce sont tous els accessoires du réseau : coude, raccord, cône...

# topologique ou pas

2 tables sont disponibles sont identiques. La table **ass_piece_hors_topo** n'est pas une fille de la couche **noeud_reseau**.

Cela permet de faire la différence entre les pièces qui "coupent" le réseau et celles qui n'ont pas d'influence sur le tracé ou l'écoulement des eaux, en vue de la modélisation ou de la simplification des tracés.

**Toutefois, le rattachement à un noeud dépend des bases existantes, des pratiques et de la taille des pièces. C'est pour cela que les tables sont identiques.**

exemple
| piece | plutôt topologique |  |
| ------ | ------ | ------ |
|   coude   | non     |      |
|   raccord   |  non    |      |
|   té  |  oui    |   est forcément à un noeud car 3 canalisations   |
|   cône   |  oui    |  induit un changement de diametre   |
|   bouchon   |   oui   |   bloque la circulation de l'eau   |

# rattachement à la canalisation
Un seul permet d'affecter un identifiant de canalisation principale à la pièce.

Ce champs est utile que pour les pièces hors-topologie car relié à aucun noeud. En cas de topologie, c'est l'identifiant du noeud qui permet les relations.

Pour les pièces hors-topologie, celle-ci doivent être accrochée à une canalisation sans être sur un noeud, On peut donc utiliser l'indentifiant de canalisation pour retrouver toutes les pièces sur cette canalisation.
