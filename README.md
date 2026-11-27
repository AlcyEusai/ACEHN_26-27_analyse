
# ACEHN_26-27_analyse

Projet ACEHN – Exercice 2a : **All the Things You Do**

## Présentation

Cet exercice consiste à décrire les activités réalisées, leur fréquence, les tâches appréciées ou reportées, les compétences mobilisées, le temps consacré et les dépenses associées.

- [Questionnaire Google Forms](https://docs.google.com/forms/d/e/1FAIpQLSfg5pIRh_X1GrSdhlc9ckMtGdgmfq8KhkYrSJXl1kH4mJtpwQ/viewform)
- [Réponses au questionnaire – CSV](data/Ex2a.csv)

## Synthèse des réponses

Le quotidien décrit s'articule autour de cinq grands domaines :

- **Travail et déplacements** : activité salariée, déplacements en voiture et organisation de la journée.
- **Études et recherche** : Master 2 Humanités numériques (ACEHN), travaux universitaires, intelligence artificielle et relations internationales.
- **Projets numériques** : suivi de sites web, développement web et mobile, application EusAILens et analyse de données.
- **Engagements et démarches** : projets associatifs et citoyens, projets de société, candidatures et démarches administratives.
- **Vie quotidienne** : courriels, WhatsApp, préparation des repas et bilan de la journée.

Les activités les plus appréciées sont la recherche, l'intelligence artificielle, le développement numérique, la conception de sites web et la rédaction de projets de société.

Les tâches moins appréciées sont les tâches répétitives, les démarches administratives longues et le traitement continu des messages.

Les activités professionnelles, les déplacements, les courriels, WhatsApp, les projets numériques et la planification sont réalisés régulièrement. Les cours, recherches et démarches administratives sont réalisés parfois. Les candidatures dépendent des offres pertinentes.

Les tâches reportées concernent principalement les démarches administratives, les messages en attente et certaines tâches de rédaction ou de finalisation.

Les tâches simples sont la consultation des courriels, la lecture des messages, la préparation des repas et l'organisation quotidienne. Les tâches nécessitant une expertise particulière concernent le développement web et mobile, la conception d'applications, l'analyse de données, l'intelligence artificielle et la recherche documentaire.

Le travail, les déplacements, les projets numériques et les recherches universitaires mobilisent une part importante du temps.

Les principales dépenses concernent la voiture (carburant et entretien), les études, le matériel informatique, l'hébergement web et le développement des projets numériques.

## Diagramme Mermaid des activités et des réponses

```mermaid
flowchart TD
    A["Activités quotidiennes"] --> B["Travail et déplacements"]
    A --> C["Études et recherche"]
    A --> D["Projets numériques"]
    A --> E["Engagements et démarches"]
    A --> F["Vie quotidienne"]

    B --> B1["Travail salarié"]
    B --> B2["Déplacements en voiture"]

    C --> C1["Master 2 ACEHN"]
    C --> C2["Recherche en IA et relations internationales"]

    D --> D1["Sites web et application EusAILens"]
    D --> D2["Développement web et mobile"]
    D --> D3["Analyse de données et outils IA"]

    E --> E1["Projets associatifs et citoyens"]
    E --> E2["Projets de société"]
    E --> E3["Candidatures et démarches administratives"]

    F --> F1["Courriels et WhatsApp"]
    F --> F2["Repas et planification"]

    G["Tâches appréciées"] --> G1["Recherche, IA, projets numériques et conception web"]
    H["Tâches moins appréciées"] --> H1["Tâches répétitives, démarches longues et messages continus"]

    I["Fréquence"] --> I1["Régulièrement : travail, déplacements, messages et planification"]
    I --> I2["Parfois : cours, recherche et démarches"]
    I --> I3["Ponctuellement : candidatures et réunions"]

    J["Tâches reportées"] --> J1["Démarches administratives, messages en attente et finalisation"]

    K["Compétences"] --> K1["Simples : courriels, messages, repas et organisation"]
    K --> K2["Expertise : développement, applications, données et IA"]

    L["Temps mobilisé"] --> L1["Travail, déplacements, projets numériques et recherches"]

    M["Dépenses"] --> M1["Voiture : carburant et entretien"]
    M --> M2["Études, matériel informatique et hébergement web"]
```

## Données

- [Fichier CSV des réponses](data/Ex2a.csv)
- [Questionnaire Google Forms](https://docs.google.com/forms/d/e/1FAIpQLSfg5pIRh_X1GrSdhlc9ckMtGdgmfq8KhkYrSJXl1kH4mJtpwQ/viewform)
