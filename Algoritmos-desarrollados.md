***

# Image Recovery
Nota: Para el Image Recovery decidimos emplear la opción número 2 de las 3 opciones indicadas en la especificación, esta opción es en la que el programa elimina una sección de la imagen y luego la recupera.

## Creación del espacio vacío

Para esta herramienta del programa optamos por hacer una interfaz amigable con el usuario que le permitiera definir dónde emipeza y dónde terminaría el espacio vacío en la imagen, al definir estos dos puntos, inicial y final, se empieza a recorrer la imagen en esta sección. Para aspectos del Algortimo Genético guardamos una referencia del bloque a eliminar para poder comparar la referencia con los individuos generados en el Fitness. Una vez se empieza a recorrer la imagen en esta sección se avanza pixel por pixel, guardando este pixel tipo QRgb en un QVector que será nuestra referencia, una vez guardado el pixel en el vector se procede a quitarle el color a este pixel para que nos muestre un espacio vacío en la interfaz, a la vez que hace esto la función crea un QList con los colores presentes en la imagen.

```c++
void MainScreen::imageProcessing(QPoint topLeftCorner, QPoint bottomRightCorner) {
    ui->imageProgressBar->setMinimum(topLeftCorner.y());
    ui->imageProgressBar->setMaximum(bottomRightCorner.y());
    userImage = new QImage(userImagePath);
    for (int y = topLeftCorner.y(); y < bottomRightCorner.y(); ++y) {
        QRgb *line = reinterpret_cast<QRgb *>(userImage->scanLine(y));
        for (int x = topLeftCorner.x(); x < bottomRightCorner.x(); ++x) {
            QRgb &rgb = line[x];
            geneticReference.append(rgb);
            if (!colorPalette.contains(rgb)) {
                colorPalette.append(rgb);
            }
            rgb = qRgba(qRed(0), qGreen(0), qBlue(0), qAlpha(0));
        }
        ui->userImageSelect->setPixmap(QPixmap::fromImage(*userImage).scaled(ui->userImageSelect->size(), 
                                                                             Qt::AspectRatioMode::KeepAspectRatio,Qt::TransformationMode::SmoothTransformation));
        ui->imageProgressBar->setValue(y + 1);
    }
}
```

Puede encontrar el algoritmo en la clase [mainscreen.cpp](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/main/Image-Recovery/src/ui/mainscreen.cpp) en la sección de código del repositorio.

## Algoritmo Genético

Para recuperar el espacio faltante en la imagen debemos llegar al mejor resultado, para eso este algorimo cuenta con una serie de pasos que se describen a continuación:

### Creación inicial de individuos y bucle principal:

Este es el método que llamamos al empezar el algoritmo y dentro de este hay un bucle que se repite hasta 
Para la creación inicial de individuos se crea un ciclo, dentro de este se generan 10 QVector iguales al reference en un ciclo anidado se le realiza un swap aleatorio a todas las posiciones de manera que quede con una distribución totalmente aleatoria, estos individuos

```c++
void Genetic::geneticAlgorithm(QProgressBar *progressBar) {
    while (!frameCompleted) { // create generations
        generationID++; // increases the generationID counter to assign the current value to the current generation.
        DataManager::getInstance()->setGenerationsAmount(DataManager::getInstance()->getGenerationsAmount() + 1); // increases the generation amount at Data Manager class
        if (generationID == 1) { //first generation - random
            Population initialPopulation;
            for (int c = 0; c < 10; ++c) { // population of 10 chromosomes (ID: 0-9)
                QVector<QRgb> chromosomeFrame = DataManager::getInstance()->getReference(); /**< Chromosome frame. */
                for (int g = 0; g < chromosomeFrame.size(); ++g) {
                    int genSwap = rand() % chromosomeFrame.size();
                    chromosomeFrame.swapItemsAt(g, genSwap); // exchanges the QRgb at index position g with the QRgb at index position genSwap
                }
                Chromosome generationChromosome(c, chromosomeFrame); /**< Chromosome with ID c, randomly generated frame and a score fitness of 0 (default). */
                initialPopulation.chromosomeList.append(generationChromosome); // adds the new chromosome to population
            }
            population = initialPopulation;
        } else {
            selection(population);
            mutation(population);
        }
        fitness(population);
        checkProgress(generationID);
        // update app progress bar
        progress = population.chromosomeList[population.fitChromosome].fitness;
        if (progressBar->value() < progress) {
            progressBar->setValue(progress);
        }
    }
}
```

### Fitness:



```c++
void Genetic::fitness(Population &generation) {
    int bestChromosome = 0;
    for (int i = 0; i < 10; ++i) {
        accuracyMeter(generation.chromosomeList[i]);
        if (generation.chromosomeList[bestChromosome].fitness < generation.chromosomeList[i].fitness) {
            bestChromosome = i;
        }
    }
    generation.fitChromosome = bestChromosome;
}
```

### Selección:



```c++
void Genetic::selection(Population &generation) {
    int parentA = generation.fitChromosome;
    int parentB = 0;
    if (parentA == 0) {
        parentB = 1;
    }
    for (int c = 0; c < 10; ++c) {
        if (parentA != c && generation.chromosomeList[parentB].fitness < generation.chromosomeList[c].fitness) {
            parentB = c;
        }
    }
    crossover(generation.chromosomeList[parentA], generation.chromosomeList[parentB]);
}
```

### Reproducción:



```c++
void Genetic::crossover(const Chromosome &parentA, const Chromosome &parentB) {
    int referenceSize = parentA.frame.size();
    int half = referenceSize / 2;
    int third = referenceSize / 3;
    int quarter = referenceSize / 4;
    int eighth = referenceSize / 8;
    Population crossPopulation;
    QVector<QRgb> childFrame;
    for (int i = 0; i < 10; ++i) {
        childFrame.clear();
        switch (i) {
            case 0:
                childFrame.append(parentA.frame.sliced(0, half));
                childFrame.append(parentB.frame.sliced(half));
                break;
            case 1:
                childFrame.append(parentB.frame.sliced(0, half));
                childFrame.append(parentA.frame.sliced(half));
                break;
            case 2:
                childFrame.append(parentA.frame.sliced(0, third));
                childFrame.append(parentB.frame.sliced(third));
                break;
            case 3:
                childFrame.append(parentB.frame.sliced(0, third));
                childFrame.append(parentA.frame.sliced(third));
                break;
            case 4:
                childFrame.append(parentA.frame.sliced(0, third * 2));
                childFrame.append(parentB.frame.sliced(third * 2));
                break;
            case 5:
                childFrame.append(parentB.frame.sliced(0, third * 2));
                childFrame.append(parentA.frame.sliced(third * 2));
                break;
            case 6:
                childFrame.append(parentA.frame.sliced(0, quarter));
                childFrame.append(parentB.frame.sliced(quarter, quarter));
                childFrame.append(parentA.frame.sliced(half, quarter));
                childFrame.append(parentB.frame.sliced(quarter * 3));
                break;
            case 7:
                childFrame.append(parentB.frame.sliced(0, quarter));
                childFrame.append(parentA.frame.sliced(quarter, quarter));
                childFrame.append(parentB.frame.sliced(half, quarter));
                childFrame.append(parentA.frame.sliced(quarter * 3));
                break;
            case 8:
                childFrame.append(parentA.frame.sliced(0, eighth));
                childFrame.append(parentB.frame.sliced(eighth, eighth));
                childFrame.append(parentA.frame.sliced(quarter, eighth));
                childFrame.append(parentB.frame.sliced(eighth * 3, eighth));
                childFrame.append(parentA.frame.sliced(half, eighth));
                childFrame.append(parentB.frame.sliced(eighth * 5, eighth));
                childFrame.append(parentA.frame.sliced(quarter * 3, eighth));
                childFrame.append(parentB.frame.sliced(eighth * 7));
                break;
            case 9:
                childFrame.append(parentB.frame.sliced(0, eighth));
                childFrame.append(parentA.frame.sliced(eighth, eighth));
                childFrame.append(parentB.frame.sliced(quarter, eighth));
                childFrame.append(parentA.frame.sliced(eighth * 3, eighth));
                childFrame.append(parentB.frame.sliced(half, eighth));
                childFrame.append(parentA.frame.sliced(eighth * 5, eighth));
                childFrame.append(parentB.frame.sliced(quarter * 3, eighth));
                childFrame.append(parentA.frame.sliced(eighth * 7));
                break;
            default:
                qDebug() << "ERROR: Child identifier out of range.";
        }
        Chromosome child(i, childFrame);
        crossPopulation.chromosomeList.append(child);
    }
    population = crossPopulation;
}
```

### Mutación:



```c++
void Genetic::mutation(Population &generation) {
    QVector<QRgb> colorPalette = DataManager::getInstance()->getColorPaletteReference();
    QVector<QRgb> frameSelected;
    QVector<int> mutationsAmount;
    QList<int> gensMutated;
    for (int c = 0; c < generation.chromosomeList.size(); ++c) {
        mutationDetector(generation.chromosomeList[c]);
        frameSelected = generation.chromosomeList[c].frame;
        mutationsAmount = generation.chromosomeList[c].mutations;
        gensMutated.clear();
        for (int g = 0; g < mutationsAmount.size(); ++g) {
            int genSelected = mutationsAmount[g];
            int colorSelected = rand() % colorPalette.size();
            if (gensMutated.count(genSelected) == 0) {
                if (frameSelected[genSelected] != colorPalette[colorSelected]) {
                    frameSelected[genSelected] = colorPalette[colorSelected];
                    gensMutated.append(genSelected);
                } else {
                    --g;
                }
            } else {
                --g;
            }
            generation.chromosomeList[c].frame = frameSelected;
        }
    }
}
```

Puede encontrar el algoritmo en la clase [genetic.cpp](https://github.com/KeynerG/Project-2-Image-Recovery-Rent-a-Car/blob/main/Image-Recovery/src/algorithm/genetic.cpp) en la sección de código del repositorio.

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