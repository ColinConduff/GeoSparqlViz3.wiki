Welcome to the GeoSparqlViz3 wiki!

The following is used to create a dropdown menu that is populated by data from a response from a previous query
\[\[ data \<insert name of data\> \]\]

For example:

    select distinct ?featureType
    where { ?subject a ?object } limit 25

    select ?wkt
    where { ?feature a [[ data featureType ]] }
 
After submitting the first query, a dropdown menu is filled with the featureType data.  
When a feature type is selected from the dropdown menu, it is inserted into \[\[ data featureType \]\].  
When the second query is submitted, it will look something like this:  

    select ?wkt
    where { ?feature a <http://cegis.usgs.gov/rdf/trans#airportPoint> }

Other available bracket statements include:  

\[\[ dropdown \<insert options separated by spaces\> \]\]  

For example:  \[\[ dropdown intersection union difference \]\]

Which creates a dropdown menu that is filled with the options intersection, union, and difference.

\[\[ text \<placeholder\> \]\]

For example:  \[\[ text Hello \]\]

Which creates a text field with the placeholder text "Hello".

This can be useful for inserting a filter term into sparql queries.  

\[\[ radio <insert options separated by spaces> \]\]

which creates radio buttons with their associated options next to them.  