## Overview
The routing_service obtains the graph created by graph_builder_service from the Google Cloud Storage. A modified K-Shortest Dijkstra with Priority Queue is used to find 3 shortest paths between 2 coordinates.

## Process Description
- Downloading DB from Cloud Storage
- Finding 5 closest nodes from src and des respectively
- Multi-threaded routing from each combination of src and des to find 3 shortest paths
- Return 3 shortest routes