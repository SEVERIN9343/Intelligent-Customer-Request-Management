# Guide de reconfiguration

## Prérequis

- Une instance n8n.
- Un compte Google autorisé.
- Un accès à Google Sheets.
- Un compte Gmail autorisé.
- Un accès à l'API OpenAI.

## 1. Préparation des données

Importer le classeur suivant dans Google Sheets :

[Classeur de configuration](../data/tables/customer-request-tables.xlsx)

Conserver les noms des feuilles et leurs en-têtes.

Le classeur est volontairement vide hors en-têtes.

Renseigner les services et les destinataires de test avant toute exécution.

## 2. Importation du workflow

Importer le fichier JSON :

[Workflow n8n](../workflows/customer-request-management.json)

Ne pas activer le workflow avant la fin de la configuration.

## 3. Configuration des credentials

Reconfigurer les connexions :

- Google Sheets.
- OpenAI.
- Gmail.

Les credentials d'origine ne sont pas inclus dans le dépôt.

## 4. Configuration Google Sheets

Sélectionner le nouveau classeur dans chaque nœud concerné.

Vérifier les noms des feuilles, les colonnes et les expressions dynamiques.

## 5. Configuration du Webhook

Configurer le point d'entrée du workflow.

Vérifier la méthode HTTP, le chemin et les données attendues.

Mettre en place les protections adaptées avant toute exposition publique.

## 6. Configuration des agents IA

Vérifier les modèles OpenAI utilisés.

Contrôler les prompts, les schémas des analyseurs de sortie et les expressions en aval.

Les noms et types des champs doivent être cohérents entre les différentes étapes.

## 7. Configuration des destinataires

Renseigner les services commercial, technique et administratif.

Configurer les adresses de destination et les informations nécessaires à la notification du responsable.

Utiliser exclusivement des adresses de test pendant la validation.

## 8. Validation fonctionnelle

Tester les scénarios suivants :

- Client existant.
- Nouveau client.
- Demande valide.
- Demande invalide.
- Routage vers chaque service.
- Destinataire introuvable.
- Rédaction et envoi du message.
- Notification du responsable.
- Historisation.
- Erreur d'envoi Gmail.

## 9. Activation

Activer le workflow uniquement après validation des scénarios, des autorisations et des mesures de sécurité.