# Rapport d'anonymisation — V1

## Objectif

Préparer une version partageable du projet sans exposer les informations confidentielles de l'environnement d'origine.

## Vérifications déclarées

| Élément | Résultat |
|---|---|
| 30 éléments du workflow | Conservés |
| Prompts des agents IA | Identiques |
| Expressions JavaScript | Identiques |
| Connexions entre les nœuds | Identiques |
| Logique métier | Préservée |
| Credentials Google Sheets | Supprimés |
| Credentials OpenAI | Supprimés |
| Credentials Gmail | Supprimés |
| Identifiants privés du Webhook | Supprimés |
| Identifiants Google Sheets | Anonymisés |
| Identifiants de l'instance n8n | Supprimés |

## Anonymisation du classeur

Le classeur a été vidé de ses données.

Les feuilles et les en-têtes nécessaires à la reconfiguration ont été conservés.

Aucune donnée client réelle ne doit être présente dans la version publiée.

## Préservation des originaux

Selon le rapport d'anonymisation, les fichiers d'origine ont été conservés sans modification.

## Points techniques identifiés

Des différences préexistantes entre certains champs des analyseurs IA et les expressions utilisées en aval ont été signalées.

Ces différences n'ont pas été corrigées pendant l'anonymisation afin de préserver la logique d'origine.

## Conclusion

Les vérifications statiques sont déclarées validées.

Aucun nouveau test d'exécution dans n8n n'a été effectué après anonymisation.

Une reconfiguration et une validation fonctionnelle restent nécessaires.