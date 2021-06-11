This page provides an overview of significant files in the src folders 
## builders
|Folder|Content|
|-|-|
|datamall| Datamall API related connection classes|
|geotools| SHP parsing |
|gmap| Google Maps Directions API connection classes|

`BusGraphBuilder.java` and `MrtGraphBuilder.java`, as their names suggest, create a list of `Node` and `Vertex` to add to the SQLite database. They each return a list of `Node` to connect train stations and buses.

## config
`application.yml` configuration related static classes

## controllers
Rest Controllers

## models
- `config` folder: Configuration related non-static classes
- `BranchInfo.java`: Handle branching in `MrtGraphBuilder.java`
- `Node.java` and `Vertex.java`: Storing of nodes and vertices for processing and submitting to database

## utils
- `CloudStorageHandler.java`: Sending `graph.db` to Google Cloud Storage
- `DataSource.java`: HikariDataSource static class
- `DatastoreHandler.java`: Retrieving API keys and sending walkSpeed to Google Cloud Datastore
- `SQLiteHandler.java`: Convert Node and Vertex list to SQL statements; commit() closes connection and submits all transactions
- `Utils.java`: Static utility class used for globals and regex boolean checks 