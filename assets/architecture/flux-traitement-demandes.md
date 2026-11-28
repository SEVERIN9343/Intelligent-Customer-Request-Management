# Flux détaillé de traitement des demandes clients

```mermaid
flowchart TD
    A["Reception demande - Webhook"]
    B["Rechercher contact client"]
    C{"Contact trouve ?"}
    D["Preparer demande - Contact existant"]
    E["Creer nouveau contact"]
    F["Preparer demande - Nouveau contact"]
    G["Fusionner donnees client"]
    H["Agent IA - Analyser la demande"]
    H1["Modele OpenAI"]
    H2["Analyseur de sortie structuree"]
    I{"Demande valide ?"}
    J{"Routage vers le service"}
    K["Rechercher destinataire"]
    L{"Destinataire trouve ?"}
    M["Journal erreur destinataire"]
    N["Preparer donnees de redaction"]
    O["Agent IA - Rediger email"]
    O1["Modele OpenAI"]
    O2["Analyseur de sortie structuree"]
    P["Service envoi email - Gmail"]
    Q["Journal erreur envoi"]
    R{"Notification responsable requise ?"}
    S["Notifier le responsable"]
    T["Enregistrer historique demande"]
    U["Fin de la branche"]

    A --> B --> C
    C -->|Oui| D --> G
    C -->|Non| E --> F --> G
    G --> H
    H1 -.-> H
    H2 -.-> H
    H --> I
    I -->|Non| U
    I -->|Oui| J
    J -->|Commercial| K
    J -->|Technique| K
    J -->|Administratif| K
    K --> L
    L -->|Non| M
    L -->|Oui| N --> O
    O1 -.-> O
    O2 -.-> O
    O --> P
    P -->|Erreur| Q
    P -->|Succes| R
    R -->|Oui| S --> T
    R -->|Non| T

    classDef automation fill:#EA580C,stroke:#C2410C,color:#fff
    classDef data fill:#2563EB,stroke:#1D4ED8,color:#fff
    classDef ai fill:#059669,stroke:#047857,color:#fff
    classDef decision fill:#7C3AED,stroke:#6D28D9,color:#fff
    classDef error fill:#DC2626,stroke:#B91C1C,color:#fff

    class A,D,F,G,N,P,S automation
    class B,E,K,T data
    class H,H1,H2,O,O1,O2 ai
    class C,I,J,L,R decision
    class M,Q error
```

Ce schéma représente le flux fonctionnel visible dans le workflow V1.

[Retour à la documentation technique](../../docs/ARCHITECTURE.md)