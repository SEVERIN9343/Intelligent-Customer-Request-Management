# Intelligent Customer Request Management

![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Automation](https://img.shields.io/badge/Automation-n8n-EA4B71)
![AI](https://img.shields.io/badge/AI-OpenAI-412991)
![Database](https://img.shields.io/badge/Data-Google_Sheets-34A853)
![Email](https://img.shields.io/badge/Email-Gmail-EA4335)

## Présentation du projet

Intelligent Customer Request Management est une solution d'automatisation intelligente du traitement des demandes clients.

Le projet combine identification des contacts, qualification des demandes par intelligence artificielle, routage métier, rédaction automatique des e-mails, notifications et historisation.

## Problématique métier

Dans une organisation, le traitement manuel des demandes clients peut entraîner des erreurs d'affectation, des délais de transmission et un manque de traçabilité.

Cette solution vise à automatiser les opérations répétitives et à faciliter la transmission des demandes vers les services concernés.

## Objectifs

- Automatiser la réception des demandes clients.
- Centraliser les informations des contacts.
- Identifier les clients existants et créer les nouveaux contacts.
- Qualifier les demandes grâce à l'intelligence artificielle.
- Orienter les demandes vers les services concernés.
- Automatiser la rédaction et l'envoi des e-mails.
- Notifier les responsables selon les conditions définies.
- Assurer la traçabilité des demandes et des erreurs.

## Fonctionnalités principales

### Identification des clients

- Réception des données via un Webhook.
- Recherche du contact dans Google Sheets.
- Création automatique des nouveaux contacts.
- Préparation et fusion des données clients.

### Analyse intelligente

- Analyse de la demande par un premier agent IA.
- Qualification métier.
- Contrôle de la validité de la demande.
- Structuration des résultats.

### Routage métier

Orientation des demandes vers trois services :

- Commercial.
- Technique.
- Administratif.

Les destinataires sont recherchés dans une table de configuration dédiée.

### Rédaction et distribution

Un second agent IA prépare le contenu de l'e-mail destiné au service concerné.

La transmission est effectuée automatiquement via Gmail.

### Notification et historisation

- Notification conditionnelle du responsable.
- Enregistrement des demandes dans Google Sheets.
- Journalisation des destinataires introuvables.
- Journalisation des erreurs d'envoi Gmail.

## Stack technique

| Technologie | Utilisation |
|---|---|
| n8n | Orchestration du workflow |
| Webhook | Réception des demandes |
| OpenAI | Analyse et rédaction intelligente |
| Structured Output Parser | Structuration des sorties IA |
| Google Sheets | Contacts, configuration et historique |
| Gmail | Transmission et notifications |
| Expressions JavaScript | Manipulation et mapping des données |

## Architecture globale

```mermaid
flowchart TD
    A["Reception Webhook"]
    B["Identification du client"]
    C["Analyse IA de la demande"]
    D["Routage vers le service"]
    E["Redaction IA"]
    F["Envoi Gmail"]
    G["Notification conditionnelle"]
    H["Historisation"]
    I["Journal des erreurs"]

    A --> B --> C --> D --> E --> F
    F --> G --> H
    D -->|Destinataire introuvable| I
    F -->|Erreur envoi| I
```

[Architecture technique complète](docs/ARCHITECTURE.md)

[Schéma détaillé du traitement](assets/architecture/flux-traitement-demandes.md)

## Workflow n8n

![Workflow de gestion des demandes clients](assets/screenshots/workflow-demandes-clients.png.JPG)   

Le workflow est organisé en six blocs fonctionnels et comporte 30 éléments selon le rapport d'anonymisation.

## Organisation des données

Le classeur comprend cinq feuilles fonctionnelles :

- Contacts clients.
- Services et destinataires.
- Historique des demandes.
- Journal des destinataires introuvables.
- Journal des erreurs d'envoi Gmail.

Le modèle fourni est anonymisé et ne contient que les en-têtes.

[Classeur de configuration](data/tables/customer-request-tables.xlsx)

## Bénéfices attendus

### Automatisation

- Réduction des opérations manuelles.
- Qualification automatique des demandes.
- Transmission directe aux services concernés.

### Pilotage

- Centralisation des informations.
- Historisation des demandes.
- Suivi des erreurs.

### Qualité de service

- Réduction des risques d'erreur d'affectation.
- Amélioration de la traçabilité.
- Notification des responsables lorsque nécessaire.

## Installation

1. Importer le workflow JSON dans n8n.
2. Importer le classeur dans Google Sheets.
3. Configurer les credentials Google Sheets, OpenAI et Gmail.
4. Renseigner les services et destinataires.
5. Configurer le Webhook.
6. Vérifier les mappings et les sorties IA.
7. Exécuter les tests avant activation.

[Workflow n8n](workflows/customer-request-management.json)

[Guide de reconfiguration](docs/GUIDE_RECONFIGURATION.md)

## Documentation

- [Architecture technique](docs/ARCHITECTURE.md)
- [Guide de reconfiguration](docs/GUIDE_RECONFIGURATION.md)
- [Rapport d'anonymisation](docs/RAPPORT_ANONYMISATION.md)
- [Rapport de tests](docs/RAPPORT_TESTS.md)
- [Sécurité et confidentialité](docs/SECURITE.md)
- [Roadmap V2](docs/ROADMAP_V2.md)
- [Historique des versions](CHANGELOG.md)

## Confidentialité

Les références privées aux credentials, aux identifiants Google Sheets et au Webhook ont été retirées ou anonymisées selon le rapport de préparation.

Les données clients ne sont pas incluses dans le classeur publié.

## Statut du projet

Version 1.0.0.

Cette V1 pose les bases d'une solution intelligente de traitement automatisé des demandes clients.

Une reconfiguration et une validation fonctionnelle sont nécessaires avant toute utilisation opérationnelle.
