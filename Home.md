# How To: Create and Visualize A Query
## 1. Register and Log in 

## 2. Create a Sparql Endpoint
    * Click the "Sparql Endpoints" link at the top of the page
    
    * Click the "New Sparql Endpoint" button
    
    * Enter in a description of the endpoint under "Name" 
    
    * Enter in a valid sparql endpoint under "Endpoint"
        * For example, http://usgs-ybother.srv.mst.edu/fuseki/NHD/query
    
    * Click the "Submit" button 

## 3. Create a Sparql Query 
    * Click the "Sparql Queries" link at the top of the page
    
    * Click the "New Sparql Query" button
    
    * Enter in a description of the query under "Name"
    
    * Enter in the query under "Query
        * Comments, like "# this is a comment", are currently not allowed 
        * If your query returns Well-Known Text (wkt) data 
          and you would like to make a map layer with that data
          call the variable ?wkt in the query's "select" clause.
            * For example, SELECT DISTINCT ?wkt WHERE { ... } 
    
    * Under "Sparql Endpoint", select one of the sparql endpoints that you have created
        * Currently only your sparql endpoints will appear in this listed 
    
    * Click the "Submit" button 

## 4. Visualize the Sparql Query
    * On the "Browse Sparql Queries" page
    
    * Click the "Visualize" button next to the sparql query that you created
    
    * Click the "Submit Query" button
      * A new tab with the name of your query should appear next to the map tab (above the map)
    
    * Click the tab
      * The data generated from your query should appear in a table
      * The headings of each column correspond to the variable in the query's select clause (e.g. SELECT ?featureType)
    
    * Click the black box under the name of the query to view the query
    