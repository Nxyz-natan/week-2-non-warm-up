# Pokedex CLI

A command line Pokedex built with Python, argparse, and [PokeAPI](https://pokeapi.co/).

## Usage

| Command | Description |
|---|---|
| `pokedex search <pokemon>` | Look up a Pokemon (metric units by default) |
| `pokedex search <pokemon> --imperial` | Show height and weight in imperial units |
| `pokedex compare <pokemon1> <pokemon2>` | Compare the base stats of two Pokemon |
| `pokedex ability <ability>` | Look up an ability's effect |

## Examples

```bash
/Look up a Pokemon/
pokedex search pikachu

/Show height and weight in imperial units/
pokedex search pikachu --imperial

/Compare base stats of two Pokemon/
pokedex compare charmander squirtle

/Look up an ability's effect/
pokedex ability blaze
```
