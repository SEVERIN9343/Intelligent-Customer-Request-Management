# Rapport de tests — V1

## Objectif

Documenter les contrôles disponibles et définir les scénarios nécessaires à la validation fonctionnelle du workflow anonymisé.

## Contrôles statiques

Selon le rapport d'anonymisation :

| Contrôle | Résultat déclaré |
|---|---|
| Intégrité du JSON | Validée |
| Conservation des 30 éléments | Validée |
| Conservation des connexions | Validée |
| Conservation des prompts IA | Validée |
| Conservation des expressions | Validée |
| Préservation de la logique métier | Validée |
| Suppression des données du classeur | Validée |

## Plan de tests fonctionnels

| Scénario | Résultat attendu | Statut |
|---|---|---|
| Client existant | Réutilisation du contact | À revalider |
| Nouveau client | Création du contact | À revalider |
| Demande valide | Poursuite du traitement | À revalider |
| Demande invalide | Arrêt du traitement normal | À revalider |
| Demande commerciale | Routage commercial | À revalider |
| Demande technique | Routage technique | À revalider |
| Demande administrative | Routage administratif | À revalider |
| Destinataire absent | Journalisation de l'erreur | À revalider |
| Rédaction IA | Sortie structurée exploitable | À revalider |
| Envoi Gmail | Transmission du message | À revalider |
| Erreur Gmail | Journalisation de l'erreur | À revalider |
| Notification requise | Notification du responsable | À revalider |
| Notification non requise | Historisation sans notification | À revalider |
| Historisation | Enregistrement de la demande | À revalider |

## Point de vigilance

La cohérence entre les analyseurs de sortie IA et les expressions utilisées en aval doit être contrôlée.

## Conclusion

Les contrôles statiques déclarés concernent la préparation des fichiers.

Ce document ne présente pas de résultats d'exécution non vérifiés.

Une campagne de tests après importation est nécessaire pour valider la version publiée.