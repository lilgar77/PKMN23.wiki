
![cachier des charges](https://t4.ftcdn.net/jpg/05/44/06/39/360_F_544063955_TuS1YClaRUJ4lSeeNuPiecBxLtOcoyiJ.jpg)
# PROJET – PoKeMoN #

## 1. Objectif 🏆 ##
Modéliser un jeu de cartes Pokemon à 2 joueurs (```IA```) avec interface (```IHM```) console.

## 2. Planning ⏰ ##

- S18 – TD et TP encadrés
- S19 – TP encadré
- S20 – TP encadré
- S21 – TP encadré + revue de code (20’)
- Plus le travail tous les soirs en dehors des cours !

## 3. Les Pokemon ⚡️ ##
Les Pokemon (```Pocket Monsters```) sont de gentilles créatures passionnées par la programmation
objet en général et le C++ en particulier ; mais ça vous le saviez déjà !

#### Un Pokémon se définit, entre autres, par : ####

- un nom, une taille en m et un poids en kg;
- des points de vie PV (health point);
- une puissance de combat PC (strength power);
- et un type ;
Il existe plus d’une quinzaine de types différents2
 #### Nous nous concentrons ici sur quatre catégories : ####
1. Les Pokemon de type ```EAU``` : ils possèdent un nombre de nageoires. Ces Pokemon ne se
déplacent que dans la mer à une vitesse = poids * nombre de nageoires / 25 ;

2. Les Pokemon de type ```FEU``` : ils possèdent un nombre de pattes. Ces Pokemon se déplacent
sur la terre à une vitesse = nombre de pattes * poids * 0,03 ;

3. Les Pokemon de type ```PLANTE``` : ils se déplacent sur la terre très lentement à une vitesse =
10 / (poids * taille) ;

4. Les Pokemon de type ```ELECTRIK``` : ils possèdent un nombre de pattes, un nombre d’ailes,
ainsi qu’une intensité en mA. Au contraire des Pokemon de type PLANTE, ils se déplacent sur
la terre ou dans les airs très vite à une vitesse = (nombre de pattes + nombre d’ailes) * intensité * 0,05.

La vitesse permet de déterminer le Pokemon qui attaque en premier lors d’un combat.
Les Pokemon de type EAU sont super efficaces contre les Pokemon de type FEU et leur infligent
deux fois plus de dégâts (2*PC). Par contre, ils sont très peu efficaces contre les Pokémon de type
PLANTE ou de type EAU et ne leur infligent que la moitié des dégâts (0.5*PC). Ils infligent des
dégâts normaux aux Pokemon de type ELECTRIK.

Les Pokemon de type FEU sont super efficaces contre les Pokemon de type PLANTE et leur
infligent deux fois plus de dégâts (2*PC). Par contre, ils sont très peu efficaces contre les Pokemon
de type EAU ou de type ELECTRIK et ne leur infligent que la moitié des dégâts (0.5*PC). Ils infligent
des dégâts normaux aux Pokémon de type FEU.

Les Pokemon de type ELECTRIK sont super efficaces contre les Pokemon de type EAU et leur
infligent deux fois plus de dégâts (2*PC). Par contre, ils sont très peu efficaces contre les Pokemon
de type ELECTRIK ou de type PLANTE et ne leur infligent que la moitié des dégâts (0.5*PC). Ils
infligent des dégâts normaux aux Pokémon de type FEU.

Enfin, les Pokemon de type PLANTE sont super efficaces contre les Pokemon de type ELECTRIK
et leur infligent deux fois plus de dégâts (2*PC). Par contre, ils sont très peu efficaces contre les
Pokémon de type PLANTE ou de type FEU et ne leur infligent que la moitié des dégâts (0.5*PC).
Ils infligent des dégâts normaux aux Pokémon de type EAU.


De plus, chaque Pokemon peut afficher sa description en fonction de son type :

#### Type ELECTRIK ⚡️:
``` 
« Je suis le Pokemon Pikachu (type ELECTRIK). Mon poids est de 6
kg, ma vitesse est de 2,5 km/h. J'ai 2 pattes, ma taille est de
0,4m et mon intensité est de 50 mA. » 
```

#### Type FEU 🔥:
``` 
« Je suis le Pokemon Salameche (type FEU). Mon poids est de 12 kg,
ma vitesse est de 3,9 km/h. J'ai 2 pattes, ma taille est de 0,65m.»
```

#### Type EAU 💦:
``` 
« Je suis le Pokemon Carapuce (type EAU). Mon poids est de 12 kg,
ma vitesse est de 1,9 km/h. J'ai 4 nageoires, ma taille est de 0,81m. » 
```

#### Type PLANTE ☘️:
```
 « Je suis le Pokemon Bulbizarre (type PLANTE). Mon poids est de 15kg,
 ma taille est de 0,7m, ma vitesse est de 0,9 km/h. » 
```

## 4. Les dresseurs 🧑‍💻

Un dresseur porte un nom, il a un niveau, un nombre de points donnés et une équipe de Pokemon.
Il peut attraper un Pokemon en l’ajoutant à son équipe ou en transférer un en l’enlevant de son
équipe. Le dresseur a toujours 6 Pokemon dans sa collection, identiques ou non, vivants ou KO. Il
connait la vitesse d’attaque moyenne pour l’ensemble de ses Pokemon ainsi que pour chaque type.

Enfin, un dresseur peut attaquer avec l’un des Pokemon de sa collection un autre dresseur. Le
dresseur attaqué choisit alors un Pokemon de sa collection qui combattra contre le Pokemon de
l’attaquant.

Le niveau d’un dresseur augmente à chaque fois qu’il atteint 10 points (le nombre de points est
alors réinitialisé et ne peut être négatif). Chaque dresseur engrange ou perd des points en effectuant
des actions avec les Pokemon :
- Chaque attaque sur un Pokemon  rapporte 1 point.

On peut afficher les informations du dresseur à tout moment.

## 5. L’attaque ⚡️
L’attaque la plus simple est de choisir aléatoirement les Pokemon combattants dans les équipes
respectives des 2 dresseurs. Cela pourrait être le premier niveau d’une ```IA-tak``` !

Les points de vie des 2 Pokemon en combat sont affectés.

Une meilleure IA choisit optimalement les Pokemon d’attaque (respectivement de défense) selon
les critères suivants :

- il peut être judicieux de choisir son meilleur Pokemon pour attaquer (i.e. celui qui a la meilleure
attaque, ou celui qui a le plus de points de vie, ...).
- il peut être judicieux de choisir le meilleur Pokemon pour le combat, en fonction des
caractéristiques du Pokemon déjà choisi par le dresseur attaquant.

## 6. La partie basique 🎮
Chaque dresseur démarre avec 6 Pokemon dans son équipe. Ces Pokemon sont choisis de
manière aléatoire dans la liste initiale des Pokemon enregistrée à partir du fichier texte ou BD
SQLite. Les équipes sont triées dans l’ordre naturel par type et par PC. La vitesse moyenne de
l’équipe de chaque dresseur et de chaque type de Pokemon est affichée.

Le dresseur qui a le plus haut niveau démarre la partie. En cas d’égalité le dresseur ayant la
puissance de combat totale la plus élevée démarre la partie. En cas de nouvelle égalité, le hasard
décide.

La partie se déroule en plusieurs rounds. Les dresseurs choisissent chacun à leur tour un Pokemon
dans leur collection respective pour combattre jusqu’au KO.

La vitesse du Pokemon détermine celui qui va attaquer en premier. Il est donc susceptible de faire
plusieurs attaques consécutives. En cas d’égalité c’est le plus puissant qui attaque.
La partie s’arrête lorsque tous les Pokemon de la collection d’un dresseur sont KO. On affichera
alors le résultat de la partie.

Les Pokemon de la collection non KO récupèrent leurs PV.

On peut alors enregistrer les caractéristiques d’un dresseur dans une BD SQLite et
ainsi le retrouver lors d’une prochaine partie.

#### 7. Variantes ✅

- Concernant l’IA
  - Partie « plus fort d’abord » où le Pokemon qui attaque à chaque tour est celui qui a la plus
grande ```vitesse``` parmi les Pokemon toujours en vie de l’équipe du dresseur (en les
comparant et/ou triant la collection avec l’ordre naturel ou un ordre temporaire).

- Concernant la BD
  - Les Pokemons sont choisis aléatoirement dans la base de donnée ```Pokemon.db``` pour remplir les PokeDex des dresseurs. 

- Sauvegarde des données
   - Les données (les Pokemon, les dresseurs et leur collection) sont stockées sur une BD SQlite
à la place d’un fichier.
