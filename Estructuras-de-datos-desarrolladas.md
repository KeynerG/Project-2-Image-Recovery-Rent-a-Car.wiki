### Lista simplemente enlazada
```c++
#include <iostream>

#include "SimpleNode.h"

using namespace std;

/**
 * @class SimpleList
 * @brief Class for a simply linked list.
 * @tparam T
 */
template<class T>
class SimpleList {
public:
    SimpleNode<T> *head;
    SimpleNode<T> *tail;
    int len;

    /**
     * @brief Constructor of the class
     */
    SimpleList<T>();

    /**
     * @brief head getter.
     * @return head
     */
    SimpleNode<T> *getHead();

    /**
     * @brief head setter.
     * @param head
     */
    void setHead(SimpleNode<T> *head);

    /**
     * @brief tail getter.
     * @return tail
     */
    SimpleNode<T> *getTail();

    /**
     * @brief tail setter.
     * @param tail
     */
    void setTail(SimpleNode<T> *tail);

    /**
     * @brief Function to add a node with T data at the start of the list.
     * @param data
     */
    void addNodeAtStart(T data);

    /**
     * @brief Function to add a node with T data in an specific index.
     * @param index
     * @param data
     */
    void addNodeAt(int index, T data);

    /**
     * @brief Function to add a node with T data at the end of the list.
     * @param data
     */
    void addNodeAtEnd(T data);

    /**
     * @brief Function to add a node at the end of the list.
     * @param node
     */
    void addNodeAtEnd(SimpleNode<T> *node);

    /**
     * @brief Function to get the data of the node in the given index.
     * @param index
     * @return
     */
    T getNodeIn(int index);

    /**
     * @brief Function to delete the first node of the list.
     */
    void deleteFirstNode();

    /**
     * @brief Function to delete the node placed in the given index.
     * @param index
     */
    void deleteNodeAt(int index);

    /**
     * @brief Function to delete an specific node in the list.
     * @param nodeToDelete
     */
    void deleteNode(SimpleNode<T> *nodeToDelete);

    /**
     * @brief Function to delete the last node of the list.
     */
    void deleteLastNode();

    /**
     * @brief Function to  clear list.
     */
    void clearList();

    /**
     * @brief Function to print the list node's data.
     */
    void printList();
};
```


Nota: La lista simplemente enlazada utiliza otra estructura de datos que funciona a modo de nodo simple, el cual posee una estructura básica de un nodo simple tal y como se aprecia en el siguiente código:
```c++
#include <iostream>

using namespace std;

/**
 * @class SimpleNode
 * @brief Class for a simply linked node.
 * @tparam T 
 */
template<class T>
class SimpleNode {
public:
    SimpleNode<T> *next;
    T data;

    /**
     * @brief Class default constructor.
     */
    SimpleNode();

    /**
     * @brief next getter.
     * @return next
     */
    SimpleNode<T> *getNext();

    /**
     * @brief next setter.
     * @param next 
     */
    void setNext(SimpleNode<T> *next);

    /**
     * @brief data getter.
     * @return data
     */
    T getData();

    /**
     * @brief data setter.
     * @param data 
     */
    void setData(T data);
};
```

***

### Grafo de _n_ vértices y conexiones aleatorias
```c++

```