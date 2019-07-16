# Le projet npuzzle:

Le projet a pour objectif de creer un solver de taquin de dimension N*N

## Input
Le programme prend en entré un fichier contenant le taquin ainsi des possibles commentaires

### Exemple de fichier d'entree:
```
# This puzzle is solvable
3
7 5 0
2 3 8
4 6 1
```

## Output:

* liste de chemin de l'état initial a l'état final

* statistique

## Algorithme A*:

L'algorithme A*, est un algo de recherche dans un graphe permettant de trouver le chemin entre un noeud initial et un noeud final.

### Présentation de l'algorithme A*

```
L'algorithme A* est un algorithme de recherche de chemin dans un graphe entre un nœud initial et un nœud final. 
Il utilise une évaluation heuristique sur chaque nœud pour estimer le meilleur chemin y passant, et visite 
ensuite les nœuds par ordre de cette évaluation heuristique. C'est un algorithme simple, ne nécessitant pas de 
prétraitement, et ne consommant que peu de mémoire.

Pour l'algo A*        on va mettre le g(n) a 1
Pour le greedy search on va mettre le g(n) a 0
```
## fonction de cout

```
g(n) est le cout de l’etat initial a l’etat n
h(n) est le cout estime pour atteindre l’etat final
f(n) est le cout total estime pour aller de l’etat initial a l’etat final
```
## Heuristique

Une heuristique admissible ne surestime jamais le coˆut r´eel pour atteindre
le but. Elle est optimiste

### gaschnig:
Gaschnig a introduit le 9MAXSWAP problème, "une case peut bouger du carré A au B si B est blanc mais A et B non pas besoin d'être adjacent" afin de résoudre ce problème dans notre algorithme nous appliquons MAXSORT comme une heuristique pour le jeu de puzzle, nous prenons le nombre de commutateurs comme coût heuristique pour tout nœud de recherche.


### hamming : 
La distance de hamming, appelée aussi "Tiles Out-of-place" compte simplement toutes les pièces mal placées.

### manhattan : 
La distance de Manhattan, appelée aussi taxi-distance, est la distance entre deux points parcourue par un taxi 
lorsqu'il se déplace dans une ville où les rues sont agencées selon un réseau ou quadrillage.

Dans le cas du npuzzle

## ALGO A* généraliste speudocode
```
OpenList : contient la liste des possible
ClosedList : contient les chemins déjà exploré

Ajouter l'element de depart
Tant qu'il reste au moins un chemin dans notre openlist OU solution trouvé:
    Recuperer le premier element dans l'open list
    Generer les solution possible a n+1
         Pour chaque chemins non present dans la closed list ou l'open list:
             Calculer le cout du chemin : heuristique + cout lie a la profondeur de notre solution
    Si on a trouve la solution
         Retourner la solution et mettre fin a notre algo
    Sinon
         Ajouter l'element actuel a notre closed list
```

## ALGO A* pour resoudre le npuzzle.

Verifier que l'on peut résoudre le puzzle:

```
to solve :
1 8 2
x 4 3
7 6 5

target:
1 2 3
4 5 6
7 8 x

Step1 : transformation en tableau a une dimension:

unsolve : 1 8 2 0 4 3 7 6 5
target  : 1 2 3 4 5 6 7 8 0

Checker les elements ayant un a > b et incrementer un compteur N

Si a > b AND a != 0 AND b != 0
  dans ce cas incrementer N

1 : 1 > 8, 1 > 2, ..., 1 > 5
8 : 8 > 2, ...

On doit faire en sorte de creer une nouvelle matrice ayant les nombres dans l ordre apr raport au deplacement en escalier

Si dimension de la matrice est impair alors:
   true si N  est pair (even)
   false si N est impair (odd)

Si dimension de la matrice est pair alors:
      Si position de l empty element est pair alors : 
            Si N est pair et X from bottom est impair alors solvable
            Si N est impair et X from botom est impair alors solvable

```

# choix des structures de donnees a utiliser:
openlist   : priority queue pour trier les elements du plus petit au plus grand

![priority queue image](https://www.codingfriends.com/wp-content/uploads/2010/06/assignment4-part2.jpg)

closedlist : setlist pour permettre un temps d'acces en O(1) (utilise les table de hash)
![](https://github.com/wax42/n-puzzle/blob/master/ressource/complexicty.png)

# Utiliser le solver

**1) Ligne de commande :**
```
python main.py
usage: main.py [-h] -f F [-e {hamming,manhattan,gaschnig}] [--save SAVE]
               [--stats] [--factor FACTOR]
```

**2) interface web :**

```
source env/bin/activate
python3 tornado_websocket.py 
python3 file_server.py
```

## source :

https://www.geeksforgeeks.org/check-instance-15-puzzle-solvable/

https://www.codingfriends.com/index.php/2010/06/21/priority-queues/

https://en.wikipedia.org/wiki/Search_data_structure
