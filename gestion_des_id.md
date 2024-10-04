Il existe plusieurs champs d'identifiant dans le modèle.

Le modéle développé pour POSTGIS fonctionne en héritage. Cette fonction n'est pas gérée par toutes les bases de données. Toutefois pour permettre la traduction des différentes bases ou fichiers, il a été choisi de garder les identifiants des table fille.

Toutefois, le modèle se veut ouvert à d'autre base ou fichiers, des identifiants ont donc été créé sur chaque table afin de pouvoir être exporté dans des base de données ou fichiers qui gère en relation les tables.

Il y a  trois manières différentes de traduire une relation d’héritage :

* L’héritage par référence ;
* L’héritage par classe mère ;
* L’héritage par classes filles.

## Dans postgresql/postgis

Aucune autre relation n'est nécessaire. les identifiants spécifiques aux tables filles ne sont donc pas nécessaires. Une table en héritage reçoit l'identifiant de sa table mère.


## Héritage par référence

Dans notre cas, il faut que chaque table fille

## Héritage par classe mère

Tous les attributs de la table fille sont reportées dans la classe mère. Dans le modèle présent, cela voudrait dire que la classe noeud récupére les attributs de toutes les tables. Ceci est juste impossible à gérer dans notre cas de figure.

Exemple de la table noeud avec quelques tables filles !!


## Héritage par classe fille

Ici les attributs des classes mères sont ajoutés à la table fille. C'est ce qui se passe lors de l'export en geopackage (ou autre) des tables de la base.


## Conservation des id_nom_table

Ainsi chaque table à un id_nom_table afin de

- permettre un identifiant local de la table
- permettre la gestion d'une relation entre les éléments
- permettre de conserver les identifiants existants des bases déjà en place
- certains logiciels n'accepte pas de table sans clé primaire.
- il faut penser aux relations avec d'éventuelles autres bases de donénes non SIG.

Par ailleurs, dans les scripts SQL POSTGRES/POSTGIS, les identifiants sont rédigés de 3 façons afin de laisser les administrateur de base choisir (commenter ou décommenter la ligne dans le script)

> id_xxxxx text NOT NULL DEFAULT gen_random_uuid(), 
> pour POSTGRESQL >= version 13 créé un uuid par défaut
>
>id_xxxxx text NULL
> permet de récupérer un identifiant d'une base existante, peut mis en integer si besoin. Pensez à modifier la séquence de numérotation si voulez le conserver en numérotation automatique.
>
>id_xxxxx INT GENERATED ALWAYS AS IDENTITY, 
> id numerique à numérotation auto partant de 1 (pour création d'une base vierge par exemple)