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
Puede encontrar el algoritmo en la clase [Graph.cpp](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/Rent-A-Car/Rent-A-Car/src/Rent_A_Car/DataStructures/Graph/Graph.cpp) en la sección de código del repositorio.
***