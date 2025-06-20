## 🔄 Gestion des signaux dans l’architecture Angular

Ce diagramme Mermaid montre comment les **signals Angular** sont utilisés pour transmettre des informations depuis le composant parent `PokemonListPageComponent` vers ses composants enfants, tout en maintenant un comportement fluide et réactif.

```mermaid
flowchart TD
  A[PokemonListPageComponent\n(gère signaux)] --> B[PokemonFilterComponent\n(reçoit @Input)]
  A --> C[PokemonListComponent\n(reçoit @Input)]
  B --> A
  C --> D[Router vers /pokemon/:name]
  D --> E[PokemonDetailComponent]
  E --> F[Service.getPokemonDetails()]
  A --> G[Service.getPokemons()]
  C --> H[signal: pokemons[]]
  B --> I[signal: search, type]

