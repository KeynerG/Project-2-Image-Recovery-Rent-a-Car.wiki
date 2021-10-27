***

## Image Recovery

***

## Rent a Car

### Backtracking
Se desarrolló un algoritmo recursivo que calcula la ruta más corta entre dos ciudades o nodos utilizando la metodología de backtracking:
Inicialmente la función comienza con un nodo de origen y un nodo de destino determinados por el usuario, de este modo, en cada una de las depuraciones (llamadas recursivas) el algoritmo se encarga de "activar" todas aquellas conexiones que se relacionen con el nodo de origen y posteriormente determina la conexión más útil (conexión que requiera una menor capacidad de tanque), la inserta de un modo especial en una lista de posibles rutas y se avanza hacia el nodo con el que esta conexión conecta. Finalmente la función se vuelve a invocar a sí misma, conservando el nodo de destino final, pero modificando el nodo de origen, por lo tanto el caso base para romper la recursividad del algoritmo es aquel donde, tanto el nodo de origen como el de destino sean iguales, en ese momento el algoritmo posee una ruta en la lista de posibles rutas que posee un punto de origen y un punto de destino que coinciden con los solicitados por el usuario.
De esta forma se logra un algoritmo que demuestra un progreso paulatino y que determina una posible ruta final priorizando las conexiones que posean la menor capacidad posible.

**Algoritmo:**

```c++

```

***