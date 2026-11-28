# Sécurité et confidentialité

## Gestion des credentials

Les credentials doivent être configurés dans le gestionnaire d'identifiants n8n.

Aucune clé API, aucun token OAuth ni identifiant privé ne doit être publié sur GitHub.

## Sécurisation du Webhook

Avant une utilisation opérationnelle :

- Mettre en place une authentification adaptée.
- Valider les données entrantes.
- Limiter les requêtes abusives.
- Utiliser HTTPS.
- Contrôler les accès au point d'entrée.

## Protection des données clients

Les données traitées peuvent contenir des informations personnelles :

- Nom et prénom.
- Adresse e-mail.
- Numéro de téléphone.
- Entreprise.
- Contenu de la demande.

Appliquer les principes de minimisation, de limitation des accès et de conservation adaptée.

## Sécurité des agents IA

- Limiter les données transmises aux modèles.
- Traiter les demandes entrantes comme des données non fiables.
- Contrôler les sorties structurées.
- Ne pas autoriser les agents à inventer des destinataires.
- Vérifier les conditions de traitement des données personnelles.

## Gestion des destinataires

Les destinataires doivent provenir de la configuration autorisée.

Les adresses générées par un modèle IA ne doivent pas être utilisées comme source d'autorité.

## Gestion des erreurs

Les journaux doivent permettre le diagnostic sans exposer inutilement les données personnelles ou les secrets.

## Publication GitHub

Vérifier les fichiers JSON, les classeurs, les captures et l'historique Git avant publication.

Le fichier .gitignore ne supprime pas les secrets déjà enregistrés dans les commits.

## Limites

Ce document présente des recommandations de sécurité.

Il ne constitue pas un audit de sécurité ni une certification de conformité au RGPD.