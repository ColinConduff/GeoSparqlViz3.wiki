To create user interface elements, like dropdown menus, text boxes, etc., 
add bracket statements, like the following:
 * \[\[ data, \<insert name of data\> \]\] 
   * Creates a dropdown menu with options that are generated from previous queries

 * \[\[ dropdown, \<insert options separated by commas\> \]\]         
   * Creates a dropdown menu with specific options to choose from

 * \[\[ text, \<placeholder\> \]\]
   * Creates a text box 

 * \[\[ radio, \<insert options separated by commas\> \]\]
   * Creates radio buttons for different options

These UI elements can be used to expand the functionality of a chain of queries.  Instead, of writing 
several queries where the only difference is a hard-coded feature identifier, one query with a 
bracket statement, like \[\[ dropdown, feature1, feature2, feature3 \]\], can be used.

### Data Dropdown Menu
The following is used to create a dropdown menu that is populated by data from a response from a previous query
\[\[ data, \<insert name of data\> \]\]

For example:

    # query 1
    select distinct ?featureType
    where { 
      ?feature a ?featureType .
    } limit 25

    # query 2
    select ?feature
    where { 
      ?feature a <[[ data, featureType ]]> .
    }
 
After submitting the first query, a dropdown menu is filled with the featureType data.  
When a feature type is selected from the dropdown menu, it is inserted into \[\[ data, featureType \]\].  

When the second query is submitted, it will look something like this:  

    select ?feature 
    where { 
      ?feature a <http://cegis.usgs.gov/rdf/trans#airportPoint> 
    }

### Dropdown menu with hard-coded options 

\[\[ dropdown, \<insert options separated by commas\> \]\]  

For example:  \[\[ dropdown, intersection, union, difference \]\]

Which creates a dropdown menu that is filled with the options intersection, union, and difference.

A real-world example:

    PREFIX geo: <http://www.opengis.net/ont/geosparql#>
    PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
    SELECT DISTINCT ?wkt1 
    WHERE {

        # Feature 1: 
        <http://cegis.usgs.gov/rdf/gu/Features/1480089> geo:hasGeometry ?g1 .
        ?g1 geo:asWKT ?wkt1 .

        # Feature 2: 
        <http://cegis.usgs.gov/rdf/gu/Features/1480098> geo:hasGeometry ?g2 . 
        ?g2 geo:asWKT ?wktf2 . 
        BIND(?wktf2 AS ?wkt2) .

        # spatial relationship 
        FILTER (geof:[[ dropdown, sfWithin, sfEquals, sfContains, sfDisjoint, sfIntersects ]](?wkt1, ?wkt2)) .
    }

### Text Box
\[\[ text, \<placeholder\> \]\]

For example:  \[\[ text, Hello this is placeholder text in a text box \]\]

Which creates a text field with the placeholder text "Hello this is placeholder text in a text box".

This can be useful for inserting a filter term into sparql queries.  

Real-world example:

    # Filter a list of features by name
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
    SELECT DISTINCT ?feature ?name 
    WHERE { 
      # Populate dropdown menus with options from an earlier query
      ?feature rdf:type [[ data, featureType ]] . 
      ?feature [[ data, relationship ]] ?name . 

      # Add a filter term using a text box
      FILTER( regex(str(?name), "[[ text, insertName ]]", "i" ) ) .
    } 

### Radio Buttons
\[\[ radio, \<insert options separated by commas\> \]\]

which creates radio buttons with their associated options next to them. 