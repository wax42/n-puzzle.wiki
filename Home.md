ALGO A* pour resoudre le npuzzle.

Verifier que l on peut resoudre le puzzle:

```
to solve :
1 8 2
x 4 3
7 6 5

target:
1 2 3
4 5 6
7 8 x

Ste1 : tranformation en tableau a une dimension:

unsolve : 1 8 2 0 4 3 7 6 5
target  : 1 2 3 4 5 6 7 8 0

Checker les elements ayant un a > b et incrementer un compteur N

Si a > b AND a != 0 AND b != 0
  dans ce cas incrementer N

1 : 1 > 8, 1 > 2, ..., 1 > 5
8 : 8 > 2, ...


```

