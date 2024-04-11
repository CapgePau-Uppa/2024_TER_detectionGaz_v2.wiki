## Généralités
**_getPath()_** est une fonction récursive permettant pour une pièce donnée et un chemin donné, de retourner le chemin le plus court depuis la pièce donnée
## Paramètres
**_getPath()_** prend en paramètre : 
* une liste de pièce (contenant la pièce spécifiée par l'utilisateur)
* la pièce spécifiée par l'utilisateur
* un poids initié à 0
## principe de la fonction
_**getPath**_(**chemin**, **pièce_actuelle**, **poids**)

Création d'une Map **m** de chemin/poids (chaque chemin lié à son poids)

**si on se trouve dans une pièce qui est une fin :**
* le chemin est ajouté à m avec le poids du chemin
* on retourne la pièce comme chemin le plus court

**sinon pour chaque pièce p ne faisant pas partie du chemin qui borde la pièce actuelle :**
* on ajoute p au chemin
* on appelle la fonction avec comme paramètre le chemin, p, le poids + le poids de la pièce actuelle

**Pour chaque chemin présent dans m qui ne contient pas d'obstacle de niveau 3 (infranchissable) :**
* on vérifie si le chemin passe par une porte coupe feu
* * si c'est le cas on multiplie le poids du chemin par 750
* on multiplie le poids du chemin par le nombre d'obstacle de type 1 et 2 qu'il contient
* on multiplie le poids du chemin en fonction du niveau de sortie:
* * [LPEnd = LowPriorityEnd (assensceurs) *4000)]
* * [MPEnd = MediumPriorityEnd (escalier) *100)]
* * [HPEnd = HighPriorityEnd (sortie de secours) *1)]
		
**Pour finir on itère parmi m et on prend le chemin avec la pondération la plus faible et on le retourne à l'utilisateur**

## points faibles à retravailler
* on multiplie par 750 le poids du chemin si on passe par une porte coupe feu indépendemment du nombre de porte coupe feu franchie (mutliplier par le nombre de porte coupe feu franchie serait une meilleure idée)
* le traitement supposé final sur toutes les pièces est fait à chaque appel de la fonction-> il sera mis dans gans getShortestPath mais pour le moment en essayant ça, cela ne marchait plus...

