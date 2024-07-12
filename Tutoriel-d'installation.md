# TESTER LE STANDARD

## TELECHARGER

Télélcharger la préversion soit :

- en cliquant sur [ce lien .zip](https://github.com/cnigfr/Reseaux-eaux/archive/refs/tags/AC_juin_2024.zip)
- soit en téléchargeant les fichiers "source code" sur la page [release AC_juin_2024](https://github.com/cnigfr/Reseaux-eaux/releases/tag/AC_juin_2024)

## Prérequis

- Le fichier source
- QGIS, version 3.28 mini

éventuellement

- base postgresql 13 / postgis 2.5 (ou supérieur)

Décompressez dans le répertoire de votre choix, vous obtiendrez :

![répertoire](https://github.com/cnigfr/Reseaux-eaux/blob/main/Documentation/image_documentation/modele/installation/repertoire.png)

- collections : contient la symbologie (répertoire compatible avec resource sharing)
- Documentation : la documentation officielle, ainsi que les images du wiki
- Standard Star-Eau : contient tous les fichiers relatifs aux standard

## Test Sans installation

Dans le répertoire **Standard StaR-Eau / gabarits gpkg**, vous disposez de :

- assainissement.gpkg
- assainissement_no_style.gpkg
- eau_potable.gpkg
- eau_potable_no_style.gpkg

Dans assainissement.gpkg et eau_potable.gpkg, **il est enregistré un projet QGIS de démo**. Les fichiers indiqué \_no_style ne contiennent que les couches brutes sans style par défaut et sans projet de démo QGIS.

Vous pouvez l'ouvrir avec :

![ouvrir geopackage](https://github.com/cnigfr/Reseaux-eaux/blob/main/Documentation/image_documentation/modele/installation/ouvrir_geopackage.png)

1. choisir le fichier désiré là où vous l'avez décompressé
2. vous pouvez cliquer OK

![ouvrir projet](https://github.com/cnigfr/Reseaux-eaux/blob/main/Documentation/image_documentation/modele/installation/ouvrir_geopackage2.png)

Ce projet contient un ensemble pour se faire une idée du rendu, des formulaires et des listes de valeurs, il n'a vocation que de démo :

![vue du projet](https://github.com/cnigfr/Reseaux-eaux/blob/main/Documentation/image_documentation/modele/installation/vue_projet.png)

![vue formulaire](https://github.com/cnigfr/Reseaux-eaux/blob/main/Documentation/image_documentation/modele/installation/vue_formulaire.png)

## Test avec base POSTGRESQL/POSTGIS

Pour cela, vous devez possédez les droits pour créer une base de données, ou à minima des tables dans votre base.
_**Il est conseillé de ne pas tester dans votre base de production.**_

Dans le répertoire **[Standard StaR-Eau / base postgis](https://github.com/cnigfr/Reseaux-eaux/tree/main/Standard%20StaR-Eau/base%20postgis)**, vous trouverez des fichiers .sql qu'il faut lancer dans l'ordre de la numérotation.

Certains ajustements sont sûrement nécessaires suivant votre base de données, votre montage ou habitude de travail. N'hésiter pas à lire les commentaires dans les fichiers.

Ces fichiers créent 7 schémas commençant par stareau* et 1 afigeo*, si vous modifiez ces noms ou schémas, les fichiers de création seront à modifier.

Il n'y a _aucune donnée_ fournie dans ces fichiers !

Il n'y a _aucun projet QGIS_ fournis pour fonctionner avec la base de données (impossible de connaître les adresses, les connexions et les droits de votre base de données). Il vous faudra monter un projet avec votre logiciel SIG de toutes pièces.

Si vous utilisez QGIS, il est possible d'utiliser les styles enregistrés dans le répertoire
[**Standard StaR-Eau/fichiers QGIS/Style**](https://github.com/cnigfr/Reseaux-eaux/tree/main/Standard%20StaR-Eau/fichiers%20QGIS/Style).
