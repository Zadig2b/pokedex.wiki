## 🔄 Gestion des signaux dans l’architecture Angular

Ce diagramme Mermaid montre comment les **signals Angular** sont utilisés pour transmettre des informations depuis le composant parent `PokemonListPageComponent` vers ses composants enfants, tout en maintenant un comportement fluide et réactif.

```mermaid
flowchart TD
  A[PokemonListPageComponent\n(page wrapper)] -->|@Input search/type/sortOrder| B[PokemonFilterComponent]
  A -->|@Input search/type/sortOrder| C[PokemonListComponent]
  B -->|emit changement| A
  C -->|click sur Pokémon| D[Router vers /pokemon/:name]
  D --> E[PokemonDetailComponent]
  E -->|inject| F[PokemonService.getPokemonDetails(name)]

  A -. inject .-> G[PokemonService.getPokemons()]
  C -. signal([]) .-> H[Signal: pokemons]
  B -. signal('') .-> I[Signal: selectedType/search]

  click G "getPokemons(limit)" _blank
  click F "getPokemonDetails(name)" _blank
