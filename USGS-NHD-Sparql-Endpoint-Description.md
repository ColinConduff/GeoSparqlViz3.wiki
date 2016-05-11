The GeoSparqlViz3 application can use any SPARQL Endpoint that is capable of returning data in the JSON format.  

The USGS National Hydrography SPARQL Endpoint is available to every GeoSparqlViz3 user by default.

The SPARQL Endpoint for the USGS National Hydrography Dataset is available at:  
    
    http://usgs-ybother.srv.mst.edu/fuseki/NHD/query  

A query interface is available at:  
    
    http://usgs-ybother.srv.mst.edu/fuseki/dataset.html

The USGS NHD Sparql Endpoint was created using Apache Fuseki and Apache Jena TDB.  

Apache Fuseki is an HTTP interface to RDF data. It supports SPARQL for querying and updating, although the USGS NHD Sparql Endpoint has been configured to be read-only.  So, it can only be queried from.  

Apache Jena TDB is the triplestore that the USGS NHD RDF data is stored in.  Currently, only the data from the Atlanta, GA area is available.  

Apache Lucene is used to provide geospatial indexing for the triplestore.  More information on this is available at:  

    https://jena.apache.org/documentation/query/spatial-query.html