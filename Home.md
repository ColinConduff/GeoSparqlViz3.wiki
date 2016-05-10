
### GeoSparqlViz3 Overview
* GeoSparqlViz3 is a web application that allows users to visualize and analyze linked geospatial data.   
* Users can create SPARQL queries to query linked data from any SPARQL endpoint.  
* Users can visualize the linked data that is returned from SPARQL queries.  
    * If Well-Known Text (WKT) data is returned from a SPARQL query, map layers will be created on a map.
    * Otherwise, the data that is returned from a query is displayed in tabular form.
* Users can also create graphical user interfaces by chaining SPARQL queries and embedding a special syntax in those queries. 
    * More explanation and examples are available on other pages of this wiki.  

### Technologies Used
* Ruby on Rails (version 4.2)
    * Ruby on Rails, or simply Rails, is a web application framework written in the Ruby programming language. 
    * Rails is a model–view–controller framework, that provides default structures for a database, a web service, and web pages. 
    * It encourages and facilitates the use of web standards such as JSON or XML for data transfer.
* HTML, CSS and JavaScript are used for display and user interfacing.
* Bootstrap
    * Bootstrap is a free and open-source front-end library for creating websites and web applications. 
        * A front end web framework is an interface for the user, unlike the server-side code which resides on the "back end" or server.
    * It contains HTML- and CSS-based design templates for typography, forms, buttons, navigation and other interface components, as well as optional JavaScript extensions. 
* Openlayers 3 
    * OpenLayers is an open source JavaScript library for displaying map data in web browsers. 
    * It provides an API for building rich web-based geographic applications.
* SPARQL Protocol and RDF Query Language
    * SPARQL is a semantic query language for databases and is able to retrieve and manipulate data stored in Resource Description Framework (RDF) format.
* Apache Fuseki
    * Fuseki is an HTTP interface to RDF data. It supports SPARQL for querying.
    * The USGS National Hydrography SPARQL endpoint was created using Apache Fuseki.
        * A subset of the USGS National Hydrography Dataset is available at http://usgs-ybother.srv.mst.edu/fuseki/NHD/query
        * A query interface for this endpoint is available at http://usgs-ybother.srv.mst.edu/fuseki/dataset.html
        * The GeoSparqlViz3 application can use any SPARQL endpoint.
        * This endpoint is available to every user by default.  