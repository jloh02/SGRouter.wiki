This page provides an overview of significant files in the src folders 
## config
`application.yml` configuration related static classes

## controllers
Rest Controllers

## models
- `Node.java` and `Vertex.java`: Storing of nodes and vertices when reading from database
- `NodeDist.java`: Stores a pair of node ID and distance from source to the node
- `NodeDistList.java`: Extended ArrayList to ensure always sorted list via binary sort and enforces a maximum size of 5
- `Route.java`: Stores total time and an array of `SubRoute`
- `RouteList.java`: Similar to `NodeDistList`; Always sorted list with maximum size of 3
- `SubRoute.java`: Stored details about a particular leg of a route - time, service, node ID and node name
- `RouteState.java` and `VisitedState.java`: Refer to Routing Algorithm section

## pathfinder
- `Pathfinder.java`: Runnable to route from a source to destination
- `PathfinderExecutor.java`: Handles multi-threading and choosing src and des nodes whilst calculating the distance from queried coordinates to the src and des 

## utils
- `CloudStorageHandler.java`: Downloading `graph.db` from Google Cloud Storage
- `DataSource.java`: HikariDataSource static class
- `DatastoreHandler.java`: Retrieving API keys and walkSpeed from Google Cloud Datastore
- `SQLiteHandler.java`: Query database for nodes and vertices; Handles database resources to prevent fatal errors
- `Utils.java`: Static utility class used for globals and regex boolean checks 