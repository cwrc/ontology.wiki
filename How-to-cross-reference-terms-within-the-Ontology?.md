> aka How to add links to terms or webpages within definitions

# When trying to create a cross-reference within a term description to another term:

1. Add the following markup: `@@#TERM_NAME@@` where TERM_NAME is the name of the term within the ontology, eg: #RaceEthnicityContext, the corresponding label with the correct language will be added from the ontology with a hyperlink to the term.
ex. 

```xml 
  <skos:definition xml:lang="en">
    Gender Context is a significant subclass of context. It is associated with the Cultural Form subclass Gender, and sometimes other intersecting Cultural Forms. 
    Annotations typed as Gender Context provide information about and discussions of a person's subjectivity with regards to their gender and gender identity. 
    Gender Context provides depth to more granular categorizations of a person indicated through 
    the properties @@#hasGender@@ or @@#hasGenderSelfReported@@.
  </skos:definition>
  <skos:definition xml:lang="fr">
    Genre En Contexte est une sous-classe de contexte importante. 
    Elle est associées à la sous-classe de Forme Culturelle Gender, et parfois en croisement avec d’autres Formes Culturelles. 
    Les annotations entrées en tant que Genre En Contexte fournissent des renseignements et des discussions sur  la subjectivité d’une personne en ce qui concerne son genre et son identité genrée. 
    Genre Contexte explore plus en détails les catégorisations granulaires  d’une personne indiquées dans 
    les propriétés @@#hasGender@@ ou @@#hasGenderSelfReported@@. 
   </skos:definition>
```  
## Where the english definition in html will render as:     
    Gender Context is a significant subclass of context. It is associated with the Cultural Form subclass Gender, and sometimes other intersecting Cultural Forms. 
    Annotations typed as Gender Context provide information about and discussions of a person's subjectivity with regards to their gender and gender identity. 
    Gender Context provides depth to more granular categorizations of a person indicated through 
    the properties [has gender](sparql.cwrc.ca/testing/cwrc.html#hasGender) or [has gender (self reported)](sparql.cwrc.ca/testing/cwrc.html#hasGenderSelfReported)

## And the French definition in html will render as:
Genre En Contexte est une sous-classe de contexte importante. 
    Elle est associées à la sous-classe de Forme Culturelle Gender, et parfois en croisement avec d’autres Formes Culturelles. 
    Les annotations entrées en tant que Genre En Contexte fournissent des renseignements et des discussions sur  la subjectivité d’une personne en ce qui concerne son genre et son identité genrée. 
    Genre Contexte explore plus en détails les catégorisations granulaires  d’une personne indiquées dans 
    les propriétés [est de genre](sparql.cwrc.ca/testing/cwrc.html#hasGender) ou [est de genre (autodéclaré)](sparql.cwrc.ca/testing/cwrc.html#hasGenderSelfReported). 

# When trying to add a link to a definition or comment
Add the following markup: `@@URL@@` where URL is the url of the page desired, the title will be grabbed from the provided url and hyperlinked to  
``` xml
<skos:definition xml:lang="en">
  Activism related to HIV/AIDS, ranging from addressing attitudes to changing government policies related to treatment and medication. 
  See: @@https://en.wikipedia.org/wiki/Category:AIDS_activism@@
</skos:definition>
<skos:definition xml:lang="fr">
  Militantisme lié au sida/VIH, allant du changement des comportements aux politiques gouvernementales sur les traitements et les médicaments. 
  Voir @@https://fr.wikipedia.org/wiki/Mouvements_des_malades@@
</skos:definition>
```
Where the french definition will be rendered as:   
  Militantisme lié au sida/VIH, allant du changement des comportements aux politiques gouvernementales sur les traitements et les médicaments. 
  Voir [Mouvements des malades — Wikipédia](https://fr.wikipedia.org/wiki/Mouvements_des_malades)
