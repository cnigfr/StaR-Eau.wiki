`Principale` `table emprise`

> [!CAUTION]
> les pages de ce wiki n'ont pas fait l'objet de validation en commission, elles sont ici servies pour exemple et réflexions lors des saisies d'essais

Table mère des autres tables surfaciques.

:warning: **NE PAS INSCRIRE D’ÉLÉMENTS DIRECTEMENT DEDANS** :warning:

Cette table n'a pas vocation à être chargée dans les projets.

Elle comprend les champs communs à toutes les emprises.

# visible
L'emprise est-elle visible, si c'est celle-ci est enterrée ou virtuelle, elle ne sera pas visible. Ceci évite les recherches éventuelles d'ouvrage en surface.

# Relations avec les éléments ponctuels
Une table de relation est prévue entre les emprises (éléments surfaciques) et les noeuds (éléments ponctuels). Les ouvrages sont representés dans le modèle par une éléments ponctuels afin de garder une cohérence topologique réseau, toutefois, ils peuvent être relié à une emprise afin de materialiser leur surface réelle. Cette table de relation permet la jointure entre 1 ou plusieurs éléments ponctuels et une surface.

