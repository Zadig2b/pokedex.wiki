# 🧪 Composant de filtre – PokemonFilterComponent

Ce composant Angular permet aux utilisateurs de filtrer la liste de Pokémons selon trois critères :

- 🔍 une recherche textuelle par nom
- 🧬 un filtrage par type
- 🅰️ un tri alphabétique (ascendant ou descendant)

Il repose sur l’utilisation des **signals Angular** pour maintenir un état local réactif, et émet un événement vers le composant parent à chaque modification de filtre.

---

## 🔧 Fonctionnement

- Le composant reçoit une liste de types via **Input types**
- Il définit trois **signals internes** :
  - `search` : texte saisi
  - `selectedType` : type sélectionné
  - `sortOrder` : ordre de tri (`asc` ou `desc`)
- À chaque interaction (texte, type ou tri), un événement `filterChanged` est émis avec les valeurs actuelles

---

## 📊 Schéma du composant

```mermaid
flowchart TD
    A[PokemonFilterComponent]

    TYPES[Input_types] --> A
    SEARCH[signal_search] --> A
    TYPE[signal_selectedType] --> A
    SORT[signal_sortOrder] --> A

    onSearch --> SEARCH
    onTypeChange --> TYPE
    onSort --> SORT

    onSearch --> emitChange
    onTypeChange --> emitChange
    onSort --> emitChange

    emitChange --> Output_filterChanged
```
