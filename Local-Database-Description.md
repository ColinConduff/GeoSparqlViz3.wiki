The GeoSparqlViz3 web application currently uses SQLite3 for its local database.  

It is used to store the data related to users, sparql endpoints, and sparql queries.  

The following diagram shows the entities (User, Sparql Endpoint, Sparql Query) and the relationships between those entities.
![GeoSparqlViz3 ER Diagram](https://github.com/ColinConduff/GeoSparqlViz3/blob/master/GeoSparqlViz3ERdiagram.png)  

The recursive relationship that the Sparql Query entity has with itself is representative of how the application allows users to create chains of SPARQL queries.  