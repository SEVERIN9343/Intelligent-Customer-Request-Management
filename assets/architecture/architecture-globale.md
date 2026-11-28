# Architecture globale

```mermaid
flowchart TD
    A["Demande client"]
    B["Webhook n8n"]
    C["Identification client"]
    D[("Google Sheets - Contacts")]
    E["Agent IA 1 - Qualification"]
    F["Routage metier"]
    G[("Google Sheets - Services")]
    H["Agent IA 2 - Redaction"]
    I["Gmail"]
    J["Service destinataire"]
    K["Notification responsable"]
    L[("Historique des demandes")]
    M[("Journaux des erreurs")]

    A --> B --> C
    C <--> D
    C --> E --> F
    F <--> G
    F --> H --> I
    I --> J
    I --> K --> L
    F -->|Destinataire absent| M
    I -->|Erreur envoi| M

    classDef automation fill:#EA580C,stroke:#C2410C,color:#fff
    classDef data fill:#2563EB,stroke:#1D4ED8,color:#fff
    classDef ai fill:#059669,stroke:#047857,color:#fff
    classDef error fill:#DC2626,stroke:#B91C1C,color:#fff

    class B,C,F,I,K automation
    class D,G,L data
    class E,H ai
    class M error
```

Ce schéma présente les principaux composants et leurs interactions fonctionnelles.

[Retour à la documentation technique](../../docs/ARCHITECTURE.md)
