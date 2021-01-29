Para este proyecto se utilizaron estructuras de datos simples como lo son las listas, ya que estas permiten agrupar los datos del circuito, para que sean manipulados en los algoritmos que se crearon para realizar los distintos modo del diseñador de circuitos. De igual forma se utiliza una estructura general como lo es el grafo, el cual es de suma importancia para la implementación del algoritmo de Dijkstra.
# Listas Utilizadas
A continuación se explicará un poco más a fondo sobre las listas utilizadas
## Lista para los nombres de los elementos 
Esta lista nos facilita manipular los nombres de los elementos para separarlos y determinar las resistencias, para así aplicar loa algoritmos de ordenamiento para los nombres
## Lista para determinarlos nodos electrónicos
Este topo permite agrupar los nodos electrónicos, para poder diferenciarlos de un Nodo normal de Grafo ya que para la manipulación de estos  datos existe una lista para esto.
## Lista para los puntos de enlace de los elementos
Por medio de pequeños rectángulos se logra construir unos puntos de enlaces entre los componente, esto para que sea más agradable para el uso del usuario al realizar un circuito electrónico. Al presentarse estos puntos de enlace dentro de una lista las funcionalidades de girar y eliminar se pueden realizar correctamente.
## Lista para los cables
Esta lista es utilizada para ingresar todos los cables que unen a los componente, ya que su comportamiento de cada nodo electrónico debe diferenciarse por el valor de corriente y tensión que se les asigna.
## Grafo
Esta estructura esta compuesta por una lista con sublistas donde se encuentra toda la información de cada uno de los nodos que contiene el circuito que se esta construyendo. Por medio del grafo se puede determinar el camino de tensión más corto según los valores que se determinaron en los nodos electrónicos según la ley de Ohms.