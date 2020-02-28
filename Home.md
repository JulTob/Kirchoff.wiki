# Topologías de Kirchhoff

Una red de Kirchhoff se compone de 

### 🔴 Nodos
### ➖ Enlaces

Un conjunto de **nodos** con
`n`
elementos
`{A, B, C ...}`
debe tener al menos
`n-1`
**enlaces** 
`{α, β, γ...}`

Al menos, para tener todos los nodos conectados, en un “_**arbol**_”.

```
 A
🔴➖➖α➖➖➖🔴 B
              /
             / β
D         C /              E              F
🔴➖δ➖➖🔴➖➖➖➖γ➖➖🔴➖➖➖ε➖➖🔴

```
> Arbol de un conjunto nodal posible p, no único. 

Cada par de nodos puede estar conectado por enlaces. 

Cada par enlazado, por encima de árbol minimal, forma circuitos.

```
🔴➖➖➖➖🔴
|         /   \
|       🔴    🔴 
|         \   /
🔴➖➖➖➖🔴

```
> Circuito posible para el árbol anterior.

A cada nodo se le puede asignar un valor
`(3, π, x, e(iθ) ...)`
y (si, y solo si) a cada enlace una formula direccional.

La red debe ser coherente:
> Al recorrer los enlaces desde un nodo se debe llegar al valor del otro aplicando la formulación de enlace.

```
3              π
🔴            🔴
V  V         /^ V
|   \       /    \
|   -3     π     e(iθ)-π
-3    \   /        \
+x     V /^         V
|      🔴0          🔴 e(iθ)
|     /^  V         /^
|   -x     \     -7 + e(iθ)
|  /       +7   /
V /^         V /^
🔴           🔴
x             7
```
