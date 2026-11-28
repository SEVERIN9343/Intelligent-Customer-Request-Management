# Architecture technique — Intelligent Customer Request Management

## Présentation

Le projet repose sur un workflow n8n intégrant deux agents IA spécialisés dans le traitement des demandes clients.

Le rapport d'anonymisation indique la conservation de 30 éléments dans le workflow.

## Architecture globale

[Consulter le schéma global](../assets/architecture/architecture-globale.md)

## Flux détaillé

[Consulter le flux de traitement](../assets/architecture/flux-traitement-demandes.md)

## Bloc 1 — Réception et identification client

Le Webhook constitue le point d'entrée du workflow.

Une recherche est effectuée dans la table des contacts.

Si le client existe, ses informations sont utilisées pour préparer la demande.

Dans le cas contraire, un nouveau contact est créé.

Les deux branches convergent vers un nœud de fusion des données.

## Bloc 2 — Analyse IA de la demande

Le premier agent IA analyse les informations reçues.

Il utilise un modèle OpenAI et un analyseur de sortie structurée.

Une condition contrôle ensuite la validité de la demande.

## Bloc 3 — Routage vers le service

Un mécanisme de routage oriente les demandes selon trois catégories :

- Commercial.
- Technique.
- Administratif.

La recherche du destinataire repose sur une table Google Sheets.

Si aucun destinataire n'est trouvé, une branche dédiée enregistre l'erreur.

## Bloc 4 — Rédaction et envoi

Les informations nécessaires à la rédaction sont préparées.

Le second agent IA génère le contenu de l'e-mail avec une sortie structurée.

Gmail assure la transmission au destinataire configuré.

## Bloc 5 — Gestion des erreurs

Une branche dédiée traite les erreurs d'envoi Gmail.

Les erreurs de recherche des destinataires sont également journalisées dans Google Sheets.

## Bloc 6 — Notification et historisation

Une condition détermine si une notification du responsable est nécessaire.

Les branches convergent ensuite vers l'enregistrement de la demande dans l'historique.

## Architecture des données

Le classeur est organisé autour de cinq ensembles fonctionnels :

| Ensemble | Rôle |
|---|---|
| Contacts | Identification et informations clients |
| Services et destinataires | Configuration du routage |
| Historique | Traçabilité des demandes |
| Erreurs destinataires | Suivi des affectations impossibles |
| Erreurs Gmail | Suivi des échecs d'envoi |

## Séparation des responsabilités IA

### Agent 1

Analyse, qualification et structuration de la demande.

### Agent 2

Rédaction et structuration du message à transmettre.

La séparation permet de distinguer la qualification métier de la génération du contenu.

## Limites identifiées

Le rapport d'anonymisation signale des différences préexistantes entre certains champs des analyseurs IA et les expressions utilisées en aval.

Ces correspondances doivent être vérifiées avant une utilisation opérationnelle.

La version anonymisée n'a pas fait l'objet d'une nouvelle exécution dans n8n.

Les évolutions futures sont documentées dans la roadmap V2.
