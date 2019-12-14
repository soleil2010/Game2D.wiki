# Concept du jeu (début)

Jeu de plateforme et rpg, nous avons un personnage et son but est de conquérir un donjon sous-terrain.

Nous avons dans un niveau des ennemis plus ou moins difficiles en fonction de l'étage du donjon.

Des pièces cachées:
* salle avec un boss, en le battant les mobs de l'étage disparaissent.
* salle aux trésors, nous offre de l'équipement ramassé par les montres ( puissance des objets variant selon l'étage )

Le donjon possède plusieurs chemins:
* des chemins piégés ( beaucoup de dangers mais plus rapide )
* des chemins sans issues, mais qui rapportent des objets
* le chemin sûr ( moins de dangers mais plus long )

**Dans un futur lointain** les niveaux pourront être généré aléatoirement.

# UML

## Les différents rôles

Le jeu sera constitué d'ennemis et d'un joueur.
Ils héritent tous de Character.

[Lien de l'image](https://ibb.co/zSKHNWR), pour une meilleure qualité de lecture
![UML rôles](https://i.ibb.co/j4vp6T7/Roles.png)

## Les objets

Le jeu sera constitué de plusieurs types d'objets qui eux auront différents type d'effets

[Lien de l'image](#les-objets), pour une meilleure qualité de lecture

![UML objets]()

## Les effets

Certains objets auront un certain type d'effets.
Actuellement, il n'est possible que d'avoir des effets de régénération.

[Lien de l'image](https://ibb.co/28LwdJq), pour une meilleure qualité de lecture
![UML effets](https://i.ibb.co/3f8wcK1/Effects-of-objects.png)

# Uses Cases

[Uses cases](https://docs.google.com/document/d/1D2zsduU3CvnEI6qG7OejubWgQTZ-UEDeMILTpiGklCw/edit?usp=sharing)

# Objectifs

## 1er objectif (Release 1.0) 
`end : 12.12.2019` [commit](https://github.com/soleil2010/Game2D/commit/420d4b59efdd60942e5e9c188269afeb7769603c)

1. faire un sprite qui bouge (que la base)
2. faire un character qui hérite de sprite et qui peut sauter en plus des actions de sprite
3. faire des plateformes
4. faire une classe pour les plateformes
6. réussir à faire une interraction entre les plateformes et notre joueur

## 2ème objectif (Release 1.1)

1. Appliquer la formule d’accélération de newton à la gravité.
2. Créer un "vrai" sol

## 3ème objectif (Release 1.2)

faire un éditeur de map

1. Pouvoir placer sur le jeu des tiles
2. Définir si c'est un décor, un élément avec le quel on peut interagir ou si c'est un sol / plafond
3. Sauvegarder ce décor et pouvoir le ré-afficher


