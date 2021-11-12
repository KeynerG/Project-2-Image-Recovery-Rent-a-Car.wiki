***

# [Image Recovery](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/tree/main/Image-Recovery)
Nota: Para el Image Recovery decidimos emplear la opción de cargar la imagen completa en la aplicación y que esta permita eliminar un segmento de la imagen.

## [Eliminación del segmento de la imagen](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/ui/mainscreen.cpp#L58)

Para esta herramienta del programa optamos por hacer una interfaz amigable con el usuario que le permitiera definir dónde emipeza y dónde terminaría el espacio vacío en la imagen, al definir estos dos puntos, inicial y final, se empieza a recorrer la imagen en esta sección. Para aspectos del Algortimo Genético guardamos una referencia del bloque a eliminar para poder comparar la referencia con los individuos generados en el Fitness. Una vez se empieza a recorrer la imagen en esta sección se avanza pixel por pixel, guardando este pixel tipo QRgb en un QVector que será nuestra referencia, una vez guardado el pixel en el vector se procede a quitarle el color a este pixel para que nos muestre un espacio vacío en la interfaz, a la vez que hace esto la función crea un QList con los colores presentes en la imagen.

## [Algoritmo Genético](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/main/Image-Recovery/src/algorithm/genetic.cpp)

Para recuperar el espacio faltante en la imagen debemos llegar al mejor resultado, para eso este algorimo cuenta con una serie de pasos que se describen a continuación:

### [Creación inicial de individuos y bucle principal](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L121)

Este es el método que llamamos al empezar el algoritmo y dentro de este hay un bucle donde llamamos a los otros métodos que se repite hasta poder encontrar la solución.
Para la creación inicial de individuos se crea un ciclo, dentro de este se generan 10 QVector iguales al reference en un ciclo anidado se le realiza un [swap](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L131) aleatorio a todas las posiciones de manera que quede con una distribución totalmente aleatoria, estos individuos.

### [Fitness](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L151)

La función de [fitness](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L151) es llamada cada vez que se crea una nueva generación, ya sea la primera o las siguientes generaciones y este calcula el porcentaje de  similitud que tiene el individuo creado con el reference para cada individuo de la última generación creada.

### [Selection](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L162)

En este método se toma la última generación creada y se seleccionan a los dos individuos con el mayor fitness para enviarlos a la función de [crossover](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L176). 

### [Crossover](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L176)

Una vez el método de [selection](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L162) retornó a los dos individuos con mejor fitness, este empieza a aplicar una serie de "cortes" a los dos padres seleccionados para hacer 10 nuevos hijos a partir de los trozos cortados de los padres, de manera que los 10 hijos sean una mezcla de los dos padres en diferentes proporciones.

### [Mutation](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L252)

El método de [mutación](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L252) utiliza la [QList](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L253) que almacena los colores presentes en la imagen procesada generado por el método de procesamiento de imagen, el [QVector](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L259) de cada individuo que representa su solución al segmento faltante, finalmente se utilizan dos QList : [una](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L263) que almacena el indice del pixel distinto respecto a la referencia en la solución del individuo y [otra](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L268) que almacena el indice de los pixeles mutados durante la ejecución del método.
Para mejorar la efectividad de la mutación y encontrar la solución más optima al segmento faltante en pocas generaciones. El método de mutación modificará a todos los individuos de la generación que posean pixeles(colores) [distintos](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L112) a la referencia(solución ideal). Una vez obtiene al individuo que debe modificar, empieza a mutar aquellos pixeles que no coinciden con la solución ideal. De manera que un pixel repetirá el proceso de inversión (cambia su color con uno distinto a su actual) el color por el que cambiará será seleccionado de manera [aleatoria](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L264). Es importante agregar que la inversión solo será ejecutada por un color distinto su actual, además un mismo pixel no podrá mutar más de una vez en mismo individuo. Finalmente, al completar la mutación de todos los elementos pendientes se procede a [asignar](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L275) la nueva solución al individuo y se procede a mutar el siguiente individuo.

Una vez se hace la creación inicial se le aplica [fitness](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L151) para conocer cual fué el mejor individuo, una vez hecho esto se busca si la solución está o no (lo más probable es que no esté ya que están hechos de manera aleatoria), si la solución no está se llama a [selection](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L162), cuando seleccione los dos individuos este llama a [crossover](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L176), este crea 10 nuevos individuos y luego se llama a [mutation](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L252), este muta a estos individuos descartando los peores genes y se vuelve a llamar a [fitness](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L151) si no se encontró la solución se repite el ciclo a partir de [selection](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/6a96598328b30549875e5ddda7ce96eb5a429f59/Image-Recovery/src/algorithm/genetic.cpp#L162) hasta encontrar la solución.
El ciclo se puede apreciar mejor en el siguiente diagrama de flujo:

![GeneticDiagram](https://cdn.discordapp.com/attachments/899795917249593354/908567517419675648/GeneticDiagram.png)

***

# Rent a Car

## Generación del grafo dinámico
> Para la generación de un grafo de _n_ vértices y conexiones aleatorias se utilizó un algoritmo que sigue el siguiente proceso:
> En primera instancia se agregan al grafo la cantidad de vértices establecidos por el usuario, una vez hecho esto es necesario realizar las conexiones aleatorias pertinentes, para eso se recorre la lista de vértices y para cada uno de sus elementos se sigue el siguiente proceso:


> 1. Se establece la cantidad de conexiones que este elemento tendrá.
> 2. Se determina aleatoriamente el nodo hacia el que se hará cada conexión.
> 3. Se genera un peso aleatorio para esa conexión
> 4. Se inserta la conexión instanciada en la lista de conexiones.


> Una vez que este proceso termina únicamente se procede a eliminar las conexiones repetidas.

> **Algoritmo:**

```c++
void Graph::generateGraphOf(int nodes, QProgressBar *progress) {
    this->vertexList.clearList();
    this->edgesList.clearList();

    progress->setValue(0);

    for (int i = 0; i < nodes; i++) {
        addVertex("City " + to_string(this->vertexList.len + 1));
    }

    progress->setValue(10);

    for (int i = 1; i < this->vertexList.len + 1; i++) {

        progress->setValue(i * 100 / this->vertexList.len);

        // Generates a random number for the individual vertex connections
        srand(time(0));
        int vertexConnections;
        if (nodes == 4) {
            vertexConnections = (rand() % 3) + 1;
        } else {
            vertexConnections = (rand() % 4) + 1;
        }

        for (int j = 0; j < vertexConnections; j++) {

            // Generates a random number to select the vertex to connect
            srand(time(0));
            int vertexToConnect = (rand() % (this->vertexList.len)) + 1;

            // Generates a random number for the edge weight
            srand(time(0));
            int randomizedWeight = (rand() % 90) + 10;

            if (vertexToConnect != i and !checkEdgeExistence(i, vertexToConnect)) {
                if (this->edgesList.head == nullptr) {
                    addEdge(i, vertexToConnect, randomizedWeight);
                } else if (vertexToConnect != stoi(this->edgesList.tail->getData().getDestiny().getId()) or
                           randomizedWeight != this->edgesList.tail->getData().getWeight()) {
                    addEdge(i, vertexToConnect, randomizedWeight);
                } else {
                    j--;
                }
            } else {
                j--;
            }
        }
    }

    //Optimizes edges, deleting duplicates (inverted)
    SimpleNode<Edge> *current = edgesList.head;
    while (current != edgesList.tail) {
        SimpleNode<Edge> *nextOnes = current->getNext();
        while (nextOnes != nullptr) {
            if ((current->getData().getOrigin().getId() == nextOnes->getData().getOrigin().getId() and
                 current->getData().getDestiny().getId() == nextOnes->getData().getDestiny().getId()) or
                (current->getData().getOrigin().getId() == nextOnes->getData().getDestiny().getId() and
                 current->getData().getDestiny().getId() == nextOnes->getData().getOrigin().getId())) {
                edgesList.deleteNode(nextOnes);
            }
            nextOnes = nextOnes->getNext();
        }
        current = current->getNext();
    }

    progress->setValue(100);
}
```

> Puede encontrar el algoritmo en la clase [Graph.cpp](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/Rent-A-Car/Rent-A-Car/src/DataStructures/Graph/Graph.cpp) en la sección de código del repositorio.

## Backtracking

> Se desarrolló un algoritmo recursivo que calcula la ruta más corta entre dos ciudades o nodos utilizando la metodología de backtracking:
> Inicialmente la función comienza con un nodo de origen y un nodo de destino determinados por el usuario, de este modo, en cada una de las depuraciones (llamadas recursivas) el algoritmo se encarga de "activar" todas aquellas conexiones que se relacionen con el nodo de origen y posteriormente determina la conexión más útil (conexión que requiera una menor capacidad de tanque), la inserta de un modo especial en una 
lista de posibles rutas y se avanza hacia el nodo con el que esta conexión conecta. Finalmente la función se vuelve a invocar a sí misma, conservando el nodo de destino final, pero modificando el nodo de origen, por lo tanto el caso base para romper la recursividad del algoritmo es aquel donde, tanto el nodo de origen como el de destino sean iguales, en ese momento el algoritmo posee una ruta en la lista de posibles rutas que posee un punto de origen y un punto de destino que coinciden con los solicitados por el usuario.
> De esta forma se logra un algoritmo que demuestra un progreso paulatino y que determina una posible ruta final priorizando las conexiones que posean la menor capacidad posible.

> **Algoritmo:**

```c++
void Graph::calculateBestRouteRecursive(int originId, int destinyId) {
    // Breaking case: If the route is finished
    if (originId == destinyId) {
        SimpleNode<SimpleList<Edge>> *bestRoute = this->possibleRoutes.head;
        while (bestRoute != nullptr) {
            if (stoi(bestRoute->getData().tail->getData().getDestiny().getId()) == destinyId) {
                SimpleNode<Edge> *edg = bestRoute->getData().head;
                while (edg != nullptr) {
                    this->finalRoute.addNodeAtEnd(edg->getData());
                    edg = edg->getNext();
                }
                printFinalRoute();
                return;
            } else {
                bestRoute = bestRoute->getNext();
            }
        }
    }

    // Activates all useful connections.
    SimpleNode<Edge> *usefulConnection = this->sortedEdges.head;
    while (usefulConnection != nullptr) {
        if (stoi(usefulConnection->getData().getDestiny().getId()) == originId) {
            //usefulConnection->getData().invertOriginDestiny();
            Edge conn = Edge(usefulConnection->getData().getId(), usefulConnection->getData().getDestiny(),
                             usefulConnection->getData().getOrigin(), usefulConnection->getData().getWeight());
            activeEdges.addNodeAtEnd(conn);

            SimpleNode<Edge> *del = usefulConnection;
            usefulConnection = usefulConnection->getNext();

            sortedEdges.deleteNode(del);
        } else if (stoi(usefulConnection->getData().getOrigin().getId()) == originId) {
            activeEdges.addNodeAtEnd(usefulConnection->getData());
            SimpleNode<Edge> *del = usefulConnection;
            usefulConnection = usefulConnection->getNext();

            sortedEdges.deleteNode(del);
        } else {
            usefulConnection = usefulConnection->getNext();
        }
    }

    // Sorts the list of active connections.
    sortActiveEdgesListByWeight();

    // Gets the best connection on active connections.
    SimpleNode<Edge> *bestConnection = sortedActiveEdges.head;

    // Determines which node is the program moving to.
    int movingToNode = stoi(bestConnection->getData().getDestiny().getId());

    // Adds the best connection in a "possible routes" list. Saves the route made.
    SimpleList<Edge> possibleRoute;
    if (possibleRoutes.len <= 0) {
        possibleRoute.addNodeAtEnd(bestConnection->getData());
        possibleRoutes.addNodeAtEnd(possibleRoute);
    } else {
        SimpleNode<SimpleList<Edge>> *route = possibleRoutes.head;
        bool added = false;
        while (route != nullptr and !added) {
            SimpleNode<Edge> *routeLastEdge = route->getData().getTail();
            if (stoi(routeLastEdge->getData().getDestiny().getId()) ==
                stoi(bestConnection->getData().getOrigin().getId())) {
                route->getData().addNodeAtEnd(bestConnection);

                SimpleNode<Edge> *aux = route->getData().head;
                while (aux->getData().getId() != bestConnection->getData().getId()) {
                    possibleRoute.addNodeAtEnd(aux->getData());
                    aux = aux->getNext();
                }
                possibleRoute.addNodeAtEnd(aux->getData());

                possibleRoutes.addNodeAtEnd(possibleRoute);

                added = true;
            }
            route = route->getNext();
        }

        if (!added) {
            possibleRoute.addNodeAtEnd(bestConnection->getData());
            possibleRoutes.addNodeAtEnd(possibleRoute);
        }
    }

    sortedActiveEdges.deleteFirstNode();

    // Gets how many connections movingToNode node have.
    SimpleNode<Edge> *checker = sortedEdges.head;
    int connections = 0;
    while (checker != nullptr) {
        if (stoi(checker->getData().getOrigin().getId()) == movingToNode or
            stoi(checker->getData().getDestiny().getId()) == movingToNode) {
            connections++;
        }
        checker = checker->getNext();
    }

    // Adds n times the route copied into "possibles routes" list.
    for (int i = 0; i < connections; i++) {
        this->possibleRoutes.addNodeAtEnd(possibleRoute);
    }

    // Calls itself recursively with a new OriginId parameter.
    calculateBestRouteRecursive(movingToNode, destinyId);

}
```
> Puede encontrar el algoritmo en la clase [Graph.cpp](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/Rent-A-Car/Rent-A-Car/src/DataStructures/Graph/Graph.cpp) en la sección de código del repositorio.

***