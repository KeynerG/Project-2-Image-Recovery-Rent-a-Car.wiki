## Lista simplemente enlazada
Se implementó una lista simplemente enlazada con el fin de facilitar el manejo de datos a la hora de implementar el grafo y guardar información importante para el correcto funcionamiento del algoritmo genético. Además, esta lista simplemente enlazada es genérica, esto con el objetivo de aumentar su flexibilidad y que pudiera ser utilizada en diversas secciones del código sin tener problemas referentes a tipos de datos.

### Nodo simple
La lista simplemente enlazada utiliza otra estructura de datos que funciona a modo de nodo simple, el cual posee una estructura básica de un nodo simple. Asimismo, el nodo simple también es una estructura genérica.

***

## Grafo de _n_ vértices y conexiones aleatorias
Se implementó un grafo "dinámico" con el objetivo de utilizarlo directamente a la hora de generar el mapa de ciudades del programa Rent a Car, a la hora de generarse este grafo se basa en una cantidad _n_ determinada por el usuario para instanciar la cantidad de ciudades que el área tendrá, posteriormente este genera conexiones bidireccionales y aleatorias entre los nodos generados, dando origen a un grafo de _n_ vértices (nodos) y conexiones aleatorias.

### Vértice (nodo)
La estructura del vértice es una estructura sencilla que guarda la información esencial del nodo, tal y como lo son su ID y su nombre.

### Conexión
De igual forma, la estructura de la conexión guarda la información importante de cada una de las conexiones que se generan aleatoriamente, de este modo, la estructura guarda un ID, un peso y los nodos que conecta.