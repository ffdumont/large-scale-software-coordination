# BMAD-METHOD — pipeline de référence

*Note de travail. Description du framework public [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) (*Breakthrough Method of Agile AI-Driven Development*), pour servir de source d'hypothèses à l'analyse des paradigmes agent-natifs (cf. `99-open-questions.md`, rubrique « Intelligence artificielle et coordination agentique »). Le vocabulaire et le découpage ont évolué entre les versions v4 et v5/v6 : le schéma ci-dessous retient la structure stable, pas la nomenclature d'une version.*

## Le pipeline

```mermaid
flowchart TD
    subgraph PLAN["Phase 1 — Planification &nbsp;·&nbsp; contexte large, une seule fois"]
        direction TB
        A["Analyst<br/><i>cadrage, recherche préalable</i>"]
        B["PM<br/><i>rédige le PRD</i>"]
        C["Architect<br/><i>rédige le document d'architecture</i>"]
        A --> B --> C
    end

    C --> GATE{{"Porte humaine<br/><b>validation du plan</b>"}}

    subgraph BUILD["Phase 2 — Exécution &nbsp;·&nbsp; contexte étroit, une boucle par story"]
        direction TB
        D["PO<br/><i>découpe le plan en epics et stories</i>"]
        E["SM<br/><b>produit le story file auto-porteur</b>"]
        F["Dev<br/><i>implémente une seule story</i>"]
        G["QA<br/><i>relit, teste, valide</i>"]
        D --> E --> F --> G
        G -.->|"story suivante"| E
    end

    GATE --> D
    G --> OUT["Incrément livré"]

    C -. "règles d'architecture<br/>embarquées dans chaque story" .-> E

    classDef human fill:#fde68a,stroke:#b45309,stroke-width:2px,color:#1c1917;
    classDef key fill:#bfdbfe,stroke:#1d4ed8,stroke-width:2px,color:#1c1917;
    class GATE human;
    class C,E key;
```

## Lecture du schéma

Deux idées portent l'édifice, et ce sont les deux nœuds bleus :

1. **La planification agentique** (nœud `Architect`) — une spécification et une architecture écrites, complètes et cohérentes, existent avant la première ligne de code. Le document décide, le code exécute.
2. **L'ingénierie du contexte** (nœud `SM`) — le *story file* embarque tout ce qu'il faut pour agir : règles d'architecture applicables, critères d'acceptation, fichiers concernés. L'agent qui code ne va rien chercher ailleurs et ne pose aucune question. C'est le trait pointillé qui relie l'architecture à chaque story.

La porte humaine (nœud jaune) se franchit **une fois, sur le plan** — pas à chaque story. Le pari : l'humain valide l'intention, échantillonne l'exécution.

## Ce que le schéma ne montre pas

- **Un relais séquentiel, pas un réseau.** Aucune arête agent↔agent hors de la chaîne : la coordination entre agents pairs n'est pas traitée.
- **Le goulot de vérification.** Le nœud QA suppose une capacité de relecture humaine disponible ; à mesure que le volume produit augmente, cette capacité devient le facteur limitant du système, et le schéma ne la dimensionne pas.
- **L'échelle démontrée.** Ce pipeline est éprouvé à l'échelle d'un développeur et de ses agents, pas de plusieurs centaines de développeurs. Niveau de preuve : hypothèse, parfois revendication d'éditeur.
