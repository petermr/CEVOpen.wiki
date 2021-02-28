# InvasiveSpecies


Use this template to collect data in the print/hack and continue afterwards. Include it your wikipage. You can "steal" design ideas from other miniprojects. At the end miniprojects should have a common structure but try to use your own words. Good scientists use simple words if possible. .

## Owner and collaborators

* Kanishka Parashar

## Overview
1. The dictionary contains information about aggressive invasive plants present worldwide.
 
This should be "1-page" at a level that your classmates can understand. The world will also be looking at this. You can add hyperlinks if necessary.

Invasive species are also called as Alien Species or Non- native species. These species may arrive in new areas through natural migration or they are often introduced by the activities of other species or human. They show characteristics like- high dispersal abilities, high growth rate and broad climatic tolerance, which disturbs or modifies the ecosystem they colonize in. They have massive economic and other consequences.


## things you have done 
I have created a SPARQL Query using values.
Link: [Invasive Species](https://query.wikidata.org/#%23%23%20Selecting%20the%20prefered%20label%0A%23%23%20Selecting%20the%20prefered%20label%0ASELECT%20%2a%20WHERE%20%7B%0A%20%20VALUES%20%3Fitem%20%7B%0A%20%20%20%20%0A%20%20%20%20wd%3AQ2716675%0A%20%20%20%20wd%3AQ161114%0A%20%20%20%20wd%3AQ310961%0A%20%20%20%20wd%3AQ690645%0A%20%20%20%20wd%3AQ148882%0A%20%20%20%20wd%3AQ87583978%0A%20%20%20%20wd%3AQ3142116%0A%20%20%20%20wd%3AQ2717256%0A%20%20%20%20wd%3AQ693409%0A%20%20%20%20wd%3AQ332469%0A%20%20%20%20wd%3AQ35905%0A%20%20%20%20wd%3AQ15228001%0A%20%20%20%20wd%3AQ3013277%0A%20%20%20%20wd%3AQ271582%0A%20%20%20%20wd%3AQ141416%0A%20%20%20%20wd%3AQ2717688%0A%20%20%20%20wd%3AQ2707027%0A%20%20%20%20wd%3AQ2716094%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%0A%20%20%20%20%3Fitem%20rdfs%3Alabel%20%3FitemLabel%3B%0A%20%20%20%20%20%20skos%3AaltLabel%20%3FitemAltLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3FitemDescription.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22hi%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Fhindialtlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FhindiLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Fhindi.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22ta%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Ftamilaltlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FtamilLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Ftamil.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22es%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Fesaltlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FesLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Fes.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22fr%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Ffraltlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FfrLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Ffr.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22de%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Fdealtlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FdeLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Fde.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22zh%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Fzhaltlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FzhLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Fzh.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22ur%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Furaltlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FurLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Fur.%0A%20%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fwikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fen.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fhiwikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fhi.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Ftawikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fta.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Feswikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fes.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Ffrwikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Ffr.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fdewikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fde.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fzhwikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fzh.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Furwikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fur.wikipedia.org%2F%3E%20%7D%0A%7D)

## things you are going to do.
Try to arrange in priority order.
### create invasive species dictionary

### scope the literature
can we estimate how many papers we might retrieve?
What type of papers are most useful?

## list of things blocking you.

## list of resources you use

(e.g. EPMC, getpapers, ami, KNIME). Use links where possible

### dictionary of invasive species

Needs bottom-up creation.
(often by searching the literature)


## Issues
