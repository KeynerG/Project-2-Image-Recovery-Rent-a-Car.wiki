## Lista simplemente enlazada
Se implemento una lista simplemente enlazada con el fin de facilitar el manejo de datos a la hora de implementar el grafo y guardar informacion importante para el correcto funcionamiento del algoritmo genetico. Ademas, esta lista simplemente enlazada es generica, esto con el objetivo de aumentar su flexibilidad y que pudiera ser utilizada en diversas secciones del codigo sin tener problemas referentes a tipos de datos.

### Nodo simple
La lista simplemente enlazada utiliza otra estructura de datos que funciona a modo de nodo simple, el cual posee una estructura básica de un nodo simple. Asimismo, el nodo simple tambien es una estructura generica.


***

## Grafo de _n_ vértices y conexiones aleatorias
Se implemento un grafo "dinamico" con el objetivo de utilizarlo directamente a la hora de generar el mapa de ciudades del  programa Rent a Car, a la hora de generarse este grafo se basa en una cantidad _n_ determinada por el usuario para instanciar la cantidad de ciudades que el area tendra, posteriormente este genera conexiones bidireccionales y aleatorias entre los nodos generados, dando origen a un grafo de _n_ vertices (nodos) y conexiones aleatorias.