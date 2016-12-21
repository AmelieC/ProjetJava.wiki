## Projet de Développement informatique avancé Orienté Applications.
### Le groupe :
Amélie Courtin, Kevin Danthine, Juhani Eerola
### Notre projet :
Pacific's mysteries
Un jeu de bataille navale en 2D.
Nous conservons les règles d'origine mais nous rajouterons certaines fonctionnalités supplémentaires.
### Le jeu :
Ce jeu de société se joue à deux, l’un contre l’autre et au tour par tour. Chaque joueur possède un certain nombre de navires, le but étant de faire couler tous les navires de l’adversaire. C’est à la fois un jeu de réflexion et un jeu de hasard.
### Déroulement d'une partie :
Au début du jeu, chaque joueur place à sa guise tous les bateaux sur sa grille, de façon stratégique. Le but étant de compliquer au maximum la tache de son adversaire. Bien entendu, chaque joueur ne voit pas la grille de son adversaire.
Une fois tous les bateaux positionnés, la partie peut commencer.
A chaque tour, le joueur peut choisir une case de la grille de son adversaire qu'il désire éliminer. Si un bateau ou une partie seulement se trouve à cet emplacement, celui-ci est détruit.
A chaque tentative, une alerte visuelle détermine si le joueur a touché ou non quelque chose.
Chaque joueur possède de plus un support visuel dynamique lui indiquant les cases qu'il a déjà visées.
### Fin de la partie :
La partie se termine lorsqu'un joueur ( le perdant ) n'a plus de navires.
Ceci est une partie de bataille navale ordinaire.
### Contenu du jeu et règles personnelles:
Chaque joueur possède :
• Un porte-avion(5carreaux) • Un croiseur(4carreaux)
• Deux cuirassé(3carreaux) • Deux Destroyer(2carreaux) • Un radar(1carreau)
Les éléments ci-dessus, bien que différents par leur nom ne possèdent aucune fonction particulière. C'est à dire que le porte-avion ne diffère en rien du destroyer si ce n'est le nombre de coups nécessaires pour le détruire.
Le radar cependant est un peu particulier. En effet, il permet un espace d'ouverture visuelle plus grand de l'écran permettant d'avoir un aperçu sur la bataille. Au fur et à mesure de l'avancement de la partie, le joueur peut gagner des points en fonction des bâtiments qu'il détruit. Ces point lui permettront alors d'acheter des radars pour augmenter sa précision lors des tirs.
Attention cependant, les radars peuvent être détruits et rapportent beaucoup de points.
### Interface console:
La première version de ce jeu était très rudimentaire. En effet les joueurs s'affrontaient avec, comme seul support, une simple feuille de papier.
C'est sur ce principe que ce base la version en interface console de notre jeu. A chaque tour, le joueur est invité à entrer les coordonnées de la case qu'il désire détruire. Si un navire ennemi se trouvait à cet emplacement, un message affiche « touché ». Sinon, le message sera « raté ».
Lorsqu'un navire est totalement détruit, le message sera « touché, coulé ».ss
 
Lien Wiki : https://github.com/AmelieC/ProjetJava.wiki.git 
Lien Github : https://github.com/AmelieC/ProjetJava
 