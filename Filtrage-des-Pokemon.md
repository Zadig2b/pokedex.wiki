
# 🧩 Architecture du système de filtre – Pokédex Angular

Ce schéma explique comment les composants communiquent entre eux dans le système de filtrage des Pokémons, en mettant en évidence :

- les **composants** de l'application
- les **@Input()** et **@Output()** entre parent et enfant
- l'utilisation des **signals Angular**
- la provenance initiale des données (types)

---

## 📊 Diagramme Mermaid

```mermaid
flowchart TD
    %% STYLES
    classDef component fill:#add8ff,stroke:#0077cc,stroke-width:1.5px,color:#003366;
    classDef input fill:#a5f3b4,stroke:#1c7c54,stroke-width:1.5px,color:#124d2c;
    classDef output fill:#ffe39f,stroke:#cc9600,stroke-width:1.5px,color:#5f4000;
    classDef signal fill:#fff6b7,stroke:#b89b00,stroke-width:1.5px,color:#665200,stroke-dasharray: 5 5;
    classDef param fill:#dddddd,stroke:#888888,stroke-width:1.5px,color:#333333,stroke-dasharray: 2 2;

    %% COMPONENTS
    Page[PokemonListPageComponent]:::component
    Filter[PokemonFilterComponent]:::component
    List[PokemonListComponent]:::component

    %% EXTERNAL PARAM
    types[types depuis le Service]:::param
    typesToFilter[Input types]:::input

    %% SIGNALS
    signalSearch[signal: search]:::signal
    signalType[signal: selectedType]:::signal
    signalSort[signal: sortOrder]:::signal

    %% OUTPUT EVENT
    filterChanged[Output: filterChanged]:::output

    %% FLOW
    types --> Page
    Page --> typesToFilter
    typesToFilter --> Filter

    Page --> Filter
    Filter --> filterChanged
    filterChanged --> Page

    Page --> signalSearch
    Page --> signalType
    Page --> signalSort

    Page --> List

    signalSearch -.-> List
    signalType -.-> List
    signalSort -.-> List
```

---

## 🧠 Explication

- **PokemonListPageComponent** :
  - récupère les types depuis l’API
  - transmet ces types à `PokemonFilterComponent` via `@Input()`
  - écoute l’événement `filterChanged` de type `@Output()` pour récupérer les filtres sélectionnés
  - met à jour ses propres `signals` (`search`, `selectedType`, `sortOrder`)
  - transmet ces signaux à `PokemonListComponent` via `@Input()`

- **PokemonFilterComponent** :
  - affiche les filtres (texte, type, tri)
  - stocke les valeurs en `signals`
  - émet `filterChanged` à chaque modification

- **PokemonListComponent** :
  - reçoit les signaux du parent via `@Input()`
  - affiche dynamiquement la liste filtrée

---

## 🗂️ Légende

| Élément             | Style Mermaid      | Description                                 |
|---------------------|--------------------|---------------------------------------------|
| Composant Angular   | `:::component`      | Encadré bleu clair                          |
| Paramètre `@Input`  | `:::input`          | Encadré vert clair                          |
| Événement `@Output` | `:::output`         | Encadré jaune orangé                        |
| Signal Angular      | `:::signal`         | Encadré jaune pâle (pointillé)              |
| Donnée externe      | `:::param`          | Encadré gris (valeurs injectées dans la page) |

---

✅ **Avantages** :
- Communication claire entre composants
- Gestion d'état simplifiée via `signals`
- Faible couplage entre composants (architecture maintenable)
