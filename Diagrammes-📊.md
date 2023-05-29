![logo uml](https://static.javatpoint.com/tutorial/uml/images/uml-tutorial.png)

# Diagramme de cas d'utilisation #
``` plantuml
left to right direction

actor Player_IA as P

rectangle Game {
  P --> (Jouer)
  P --> (Regarder l'IA)
  P --> (Sauvegarder)
  

}
```



# Diagramme de classe #

```plantuml
skinparam wrapWidth 300

class Dresseur {
    - itsName: string
    - itslevel: int
    - itsnbpoints: int
    - itsmedspeed: float
    + Dresseur(itsName: string, itslevel: int)
    + display(): void
    + addPokemon(p: Pokemon*): void
    + removePokemon(choosePokemon: unsigned int): void
    + attackDresseur(Dresseurennemy: Dresseur*): void
    + increasePoints(): void
    + levelUp(): void
    + operator>(Dresseur: Dresseur&): bool
    + getItsName(): const string&
    + getLevel(): int
    + getNbpoints(): int
    + getMedspeed(): float
    + getPokemonTeam(): const vector<Pokemon*>&
}

class Electrik {
    - itsIntensity: int
    - itsWings: int
    + Electrik(name: string, height: float, weight: float, lifepoint: int, combatpower: int, nblegs: int, wings: int, intensity: int, type: typePokemon)
    + display(): void
    + attack(targetPokemon: Pokemon&): void
}

class Feu {
    + Feu(name: string, height: float, weight: float, lifepoint: int, combatpower: int, nblegs: int, type: typePokemon)
    + display(): void
    + attack(targetPokemon: Pokemon&): void
}

class Mybd {
    - db: QSqlDatabase
    + Mybd()
    + ~Mybd()
    + randompokemon(): void
    + addDresseur(dresseur: Dresseur*): void
}

class Plant {
    + Plant(name: string, height: float, weight: float, lifepoint: int, combatpower: int, speed: double, nblegs: int, type: typePokemon)
    + display(): void
    + attack(targetPokemon: Pokemon&): void
}

class Pokemon {
    - itsName: string
    - itsHeight: float
    - itsWeight: float
    - itsLifePoint: int
    - itsCombatPower: int
    - itsSpeed: int
    - itsNbLegs: int
    - itsdemageCalcul: int
    - itstype: typePokemon
    + Pokemon(name: string, height: float, weight: float, lifepoint: int, combatpower: int, nblegs: int, type: typePokemon)
    + ~Pokemon()
    + display(): void
    + attack(targetPokemon: Pokemon&): void
    + getItsLifePoint(): int
    + getItsCombatPower(): int
    + getItsSpeed(): int
    + getItsName(): string
    + getItsHeight(): float
    + getItsWeight(): float
    + getItstype(): typePokemon
    + takeDamage(damage: int): void
}

class Water {
    + Water(name: string, height: float, weight: float, lifepoint: int, combatpower: int, speed: double, nblegs: int, type: typePokemon)
    + display(): void
    + attack(targetPokemon: Pokemon&): void
}


class Game {

    + Game()
    + ~Game()
    + run()
    + displaylogo()
    + afficherBarreDeChargement(progress: int, total: int, width: int)
    + addWinnerToDatabase(winner: Dresseur*)
}

enum typePokemon {
    PokemonEAU,
    PokemonFEU,
    PokemonELECTRIK,
    PokemonPLANT
}

Dresseur "1" -- "- PokemonTeam" Pokemon
Mybd "1" -- "- dresseurs" Dresseur
Mybd "1" -- "- Pokemons" Pokemon
Game "1" -- "- dresseurs" Dresseur
Game "1" -- "- Pokemons" Pokemon

Pokemon <|-- Water
Pokemon <|-- Plant
Pokemon <|-- Electrik
Pokemon <|-- Feu


```
# Diagrammes de sequences #


## 1. Display Dresseur ##
```plantuml
participant Dresseur
participant Pokemon

note left of Dresseur: display()

Dresseur -> Dresseur: getItsName()
Dresseur -> Dresseur: getLevel()
Dresseur -> Dresseur: getNbpoints()
Dresseur -> Dresseur: getMedspeed()
Dresseur -> Dresseur: getPokemonTeam()
activate Dresseur

Dresseur -> Console: Afficher les informations du Dresseur
activate Console
Console -> Console: Afficher le nom, le niveau, les points, la vitesse moyenne du Dresseur

Dresseur -> Pokemon: Boucle pour chaque Pokémon dans PokemonTeam
activate Pokemon
loop Pour chaque Pokémon
    Pokemon -> Pokemon: display()
    Console -> Console: Afficher les informations du Pokémon
end

deactivate Console
deactivate Pokemon
deactivate Dresseur
```

## 2. Mybd ##
```plantuml

participant Mybd
participant Dresseur
participant Pokemon
participant QSqlDatabase
participant QSqlQuery

note left of Mybd: randompokemon()

Mybd -> QSqlDatabase: database()
activate QSqlDatabase

Mybd -> QSqlQuery: exec("SELECT * FROM pokemon ORDER BY RANDOM() LIMIT 1")
activate QSqlQuery

QSqlQuery -> QSqlQuery: next()
alt Enregistrement trouvé
    QSqlQuery -> Pokemon: Créer un nouveau Pokémon
    activate Pokemon

    Mybd -> Dresseur: addPokemon(Pokemon)
    activate Dresseur

    Dresseur -> Dresseur: Ajouter Pokémon à PokemonTeam
    deactivate Dresseur

    Mybd -> pokemons: Ajouter Pokémon à la liste de Pokémon
    deactivate Pokemon

    Mybd -> Console: Afficher "Random Pokemon: ..."
else
    Mybd -> Console: Afficher "No Pokemon found."
end

deactivate QSqlQuery
deactivate QSqlDatabase

```
