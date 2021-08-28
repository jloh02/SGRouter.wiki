## General Process
- Find [5 closest nodes](./Finding-Nearest-Node-or-Road) to src and des coordinates, storing both start and end nodes with their distances
- Multi-Threaded Routing
- Return Routes

## Finding Src and Des
Using the GeoTools GeodeticCalculator, the distance between the src and des coordinates and every node can be found. The nearest 5 nodes are taken to be start and end (src and des) nodes.

## Multi-Threading
To ensure the routing is fast, for each src and des pair, a thread is created. The total execution time is also limited in the `PathfinderExecutor.java` file using Java's `ExecutorService`. When a path is found, it is added synchronously to a static array of Routes in `PathfinderExecutor.java`. This allows for further optimization in the original Dijkstra code. A sub-route may now be cancelled if the current time is more than the 3rd fastest route.

## Return Routes (To be implemented)
The routes are then converted to strings to be returned to the client.