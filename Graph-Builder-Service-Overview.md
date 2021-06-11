## Overview
The graph was created for timing efficiency rather than memory efficiency. Each node on a service is connected to all nodes. During routing, this allows for simpler reduced data processing by querying the vertex database table for services that are not the same as the previous one.

![https://github.com/jloh02/SGRouter/docs/graph_builder_service/rainbow.png]

Note: All distances used are in km, while timings are in minutes. As such, speeds are in km/min

## Configuration File
The `application.yml` config file stores hard coded values. This includes: default speed/stop times and exceptions to linear vertex creation in Train Graph Building.

## Process Description
- Public transit speed and stop timing calibration
- Bus graph building
- Train graph building
- Forming vertices between bus stops and train stations
- Uploading DB to Cloud Storage