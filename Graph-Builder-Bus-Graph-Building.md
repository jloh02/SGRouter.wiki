# Bus Graph Building
The graph for bus stops are relatively easy to create directly using [LTA's Datamall](https://datamall.lta.gov.sg/content/datamall/en.html). Following the bus stops, bus services and bus routes APIs using the [API documentation](https://datamall.lta.gov.sg/content/dam/datamall/datasets/LTA_DataMall_API_User_Guide.pdf), the graph for bus stops can be generated.

The frequencies are factored in by taking `0.5*freq` and adding to each vertex. Non-operational services are not added to the database.