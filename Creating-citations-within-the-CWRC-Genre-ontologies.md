# When citing a conventional publication (book, article) within the CWRC/Genre ontologies:

1. If the citation is a conventional publication (book, article), ensure that the citation is listed at the bottom of the ontology document at http://sparql.cwrc.ca/testing/genre or http://sparql.cwrc.ca/testing/cwrc. If it is not, add it to the CWRC collection for the ontology:

* The citations for the CWRC ontology are at http://beta.cwrc.ca/islandora/object/cwrc%3Aontologysources
* The citations for the Genre ontology are at http://beta.cwrc.ca/islandora/object/cwrc%3Agenreontologysources

2. Add the citation to the description you want using the following markup:  
`<![CDATA[<a href="#CWRC_ISLANDORA_ID">(Author, Year)</a>]]>`

where CWRC_ISLANDORA_ID is the ID of the work within the CWRC citations and (Author, Year) is the human readable citation of the work. The documentation generator will link your citation to the bibliography at the end of the ontology document.  

Ex. http://beta.cwrc.ca/islandora/object/cwrc%3Ad596c4a0-ecaf-4739-8a58-3e0af7dba4c7 is a link to the cwrc entry of Orlando, where you'll find the ID to be `cwrc:d596c4a0-ecaf-4739-8a58-3e0af7dba4c7` and author to be `Brown, S., et al`  
Resulting in the citation:    
`<![CDATA[<a href="#cwrc:d596c4a0-ecaf-4739-8a58-3e0af7dba4c7">(Brown, S., et al, 2009)</a>]]>`

# When citing a LOD publication within the CWRC/Genre ontologies:

1. Ensure that a generic citation is listed at the bottom of the ontology document at http://sparql.cwrc.ca/testing/genre or http://sparql.cwrc.ca/testing/cwrc. If it is not, add it to the CWRC collection for the ontology:

* The citations for the CWRC ontology are at http://beta.cwrc.ca/islandora/object/cwrc%3Aontologysources
* The citations for the Genre ontology are at http://beta.cwrc.ca/islandora/object/cwrc%3Agenreontologysources

This is primarily to cite the entire dataset itself (eg: dbpedia, Getty) in the human readable document.

2. Add the citation to the description you want using the following markup:  
`<![CDATA[<a href="#URL_OF_LOD_RESOURCE">HUMAN_TITLE</a>]]>`  
where URL_OF_LOD_RESOURCE is the full URL that you are linking to and HUMAN_TITLE is the title of the resource that is pleasing to the eye.  
`<![CDATA[<a href="#_dbpedia_2017">(DBpedia, 2017)</a>]]>`