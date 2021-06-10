# Graph Builder Service Overview

## Overview
The graph was created for timing efficiency rather than memory efficiency. Each node on a service is connected to all nodes. During routing, this allows for simpler reduced data processing by querying the vertex database table for services that are not the same as the previous one.

## Process Description
- Configuration File
- Public transit speed and stop timing calibration
- Bus graph building
- Train graph building
- Forming vertices between bus stops and train stations
- Uploading

## Configuration File
The `application.yml` config file stores hard coded values. This includes: default speed/stop times and exceptions to linear vertex creation in Train Graph Building.

## Public transit speed and stop timing calibration
Using roughly 3-5 hard-coded pairs of locations (source and destination), the approximate speeds and stop times of buses, MRTs and LRTs can be obtained. 

For each source-destination pair, a route using only a specific bus/train service is found using the Google Maps Directions API. The Directions API returns the number of stops, time taken to travel, distance traveled and a polyline descriptor which can be decoded to form a list of coordinates taken by the bus/train. This single set of variables - time taken, distance travelled and number of stops - only allow us to find the average speed of a bus/train and does not factor in stop times which are significant in trains.



To get another set of variables, the polyline can be used. A point along the polyline located at the 95% mark of the initial route can be used as the destination. A query can then be made to the Direction API from the source to this 2nd destination, ensuring the same service is used. The mathematical calculation can be found [here](./Test)

If the API returns a route not using the same service, or there is no difference in number of stops taken (ie the same destination node was used), the destination can be changed to 90% of the initial route, decreasing the percentage in increments of 5% until 50%. After 50%, the variables are significantly smaller, making timings more volatile, hence, reducing precision.

The 3-5 data points found are then averaged to increase accuracy. In the event that mathematically invalid values are returned, default values retrieved from the config file are used.

Each timing is also given a 

## Bus Graph Building
The graph for bus stops are relatively easy to create directly using [LTA's Datamall](https://datamall.lta.gov.sg/content/datamall/en.html). Following the bus stops, bus services and bus routes APIs using the [API documentation](https://datamall.lta.gov.sg/content/dam/datamall/datasets/LTA_DataMall_API_User_Guide.pdf), the graph for bus stops can be generated. 

The frequencies are factored in by taking `0.5*freq` and adding to each vertex. Non-operational services are not added to the database.

## Train (MRT and LRT) Graph Building
Since LTA does not directly provide train data, the only data regarding trains publicly given is via the [Datamall Geospatial](https://datamall.lta.gov.sg/content/datamall/en/dynamic-data.html#Geospatial) API. Using [GeoTools](https://www.geotools.org/) and its SHP parser, the `TrainStations` and `TrainExits` features can be processed.

### Linear Train Vertex Creation
In Singapore, all train stations are given an ID (e.g. CC15). The first 2 letters indicate the line, while the following number indicate the stop sequence. Numbers are sometimes omitted due to cancelled stations. Assuming each MRT line is a straight line with no branches or loops, vertices can be created similar to that of bus stops.

### Handling Branches
Some MRT services (ie EW and CC) have branching services. Some of which require changing trains while others do not.  