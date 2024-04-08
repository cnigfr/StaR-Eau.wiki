
`table modele`

# aep_traitement
**aep traitement** : Ensemble des installations chargées de traiter les eaux brutes avant potabilisation et distribution.

Attributs | Alias de l'attribut | Définition | Type de valeurs | Valeurs possibles | Autorise les valeurs nulles | Nom RAEPA | Réglementaire | Commentaires
-- | -- | -- | -- | -- | -- | -- | -- | --
id_aep_traitement | Identifiant traitement | Clé primaire | Texte |   | Non | Non |   | Code unique donné à l'ouvrage, distinct de l'identifiant informatique
nom_usuel | Nom traitement | Nom d'usage de la station de traitement | Texte |   | Non | Non |   | Nom littéral
adresse_traitement | Adresse traitement | Adresse de la station de traitement | Texte |   | Oui | Non |   |  
debit_ref | Débit référence (m3/j) | Débit de référénce en M3/jour | Numérique |   | Oui | Non |   |  
capacite | Capacité traitement (m3/j) | Capacité de traitement en M3/jour | Numérique |   | Oui | Non |   |  
fonction_traitement | Fonction traitement | Fonction : usine, pré-traitement, post-traitement (re-chloration) | Texte | aep_fonction_traitement | Non | Non |   |  
type_desinfection | Type désinfection | Type de désinfection : UV, chlore gazeux, chlore liquide ... | Texte | aep_type_desinfection | Non | Non |   |  
telegestion |   | Télégestion / télésurveillance : Oui/non | texte | com_oui_non | Non | Non |   |  


# canalisation


Attributs | Alias de l'attribut | Définition | Type de valeurs | Valeurs possibles | Autorise les valeurs nulles | Nom RAEPA | Réglementaire | Commentaires
-- | -- | -- | -- | -- | -- | -- | -- | --
id_canalisation | Identifiant canalisation |   | Texte |   | Non | Oui |   |  
materiau | Materiau de la canalisation |   | Texte | com_materiau | Non | Oui |   | matériau de la conduite. voir pour définir familles de matériaux pour simplifier (voir Gd Lyon)
revetement_interieur | Revêtement intérieur de la canalisation | Gaine PETPeinture intérieure EpoxyGaine feutre EpoxyGaine feutre VinylestherGaine feutre PolyuréthaneGaine feutre PolyestherGaine fibre de verre EpoxyGaine fibre de verre VinylestherGaine fibre de verre PolyestherGaine fibre de verre PolyuréthaneProjection EpoxyProjection BétonPeinture intérieure Polyuréthane | Texte | com_revetement interieur | Non | Non |   | matériau de revêtement intérieur en cas de réhab
diametre_equivalent | Diamètre équivalent | Diamètre équivalent notamment pour les sections non circulaires | Numérique |   | Oui | Oui |   | Diamètre en équivalence hydraulique
raison_pose | Raison pose | Raison de la pose : Création/Renouvellement/Réhabilitation. Indicateur P 253.2 : linéaire renouvelé (y compris rehab structurante) / linéaire total | Texte | com_raison_pose | Non | Non | Oui | Création : pose d’éléments neufs où il n’en existaient pas (extension réseau, création ouvrage neuf…)Renouvellement ou remplacement : pose d’un élément en lieu et place d’un ancien élément alors abandonnéRéhabilitation : remise en état d’un élément existant sans dépose de celui-ci
type_pose | Type pose | Liste de valeurs : tranchée ouverte/fonçage/forage dirigé/ ... | Texte | com_type_pose | Non | Non |   |
mode_circulation | Mode circulation | Au sens du régime d'écoulement : gravitaire, sous pression, sous vide | Texte | com_mode_circulation | Non | Oui |   | Dans le RAEPA : gravitaire, forcé, sous vide
longueur_terrain | Longueur terrain | Longueur mesurée et saisie de la cana (ce n'est pas la longueur calculée du SIG) | Numérique |   | Oui | Oui |   | Longueur mesurée et saisie de la cana (ce n'est pas la longueur calculée du SIG)
fictif | Canalisation fictive |   | Booléen |   | Non |   |   |  