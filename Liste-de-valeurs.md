# Liste ou domaine de valeurs[^1]

Les listes sont établies suivants 3 entrées 

code | valeur | description

- **code** : 
- **valeur** : 
- **description** : 

## Qualification de l'inconnu
Les listes (sauf [com_materiau](materiau) et com_precision) sont systématiquement complétées avec des valeurs permettant de qualifier l'absence de d'attributs. On évitera de laisser des valeurs vide (NULL) pour éviter le questionnement sur l'existence ou non de la donnée.

Pour cela, sur la base des pratiques IGN, 4 lignes sont systématiquement ajoutées : 

| code | valeur | description | _commentaire_ |
| :----------: | :-------------------: | :--------: |  :----:|
| non_renseigne | Non renseigné(e) | information en recherche ou disponible mais non saisie | Information est connue mais non saisie |
| non_concerne | Non concerné(e) | information non possible ou non pertinente pour l'élément décrit | |
| non_valide | Non validé(e) | information existe mais n'est pas officiellement validée | Information est connue mais doit être validée ou confirmer avant saisie |
| non_determine | Non déterminé(e) | information inconnue ou non disponible et ne peut pas l'être | Information définitivement inconnue' ceci permet d'éviter la recherche de cette valeur qui n'est atteignable |
| autre | Autre | ne figure pas dans la liste ci-dessus. cf. commentaire | Sous réserve de place dans le commentaire et pour une valeur vraiment unique ou atypique|

## Inconvénients des valeurs NULL
* **Complexité des requêtes** : Les comparaisons avec NULL nécessitent l'utilisation de IS NULL ou IS NOT NULL au lieu des opérateurs classiques[3](https://use-the-index-luke.com/fr/sql/la-clause-where/null-dans-la-base-de-donnees-oracle).
* **Impact sur les performances** : L'indexation et le traitement des valeurs NULL peuvent parfois affecter les performances des requêtes.
* **Risques d'erreurs** : Une mauvaise gestion des NULL peut conduire à des résultats inattendus dans les calculs ou les jointures.


[^1]: La liste de valeurs est considérée comme un type simple de domaine, le concept de domaine dans les bases de données est plus riche et offre plus de fonctionnalités pour assurer l'intégrité et la cohérence des données.