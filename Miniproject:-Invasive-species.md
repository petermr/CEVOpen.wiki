# InvasiveSpecies


## Owner and collaborators

* Kanishka Parashar

## Overview
1. The dictionary contains information about aggressive invasive plants present worldwide.
2. It consists of 469 plant invasive species.
3. The dictionary contains: terms, name, taxon_name, taxon_common_name,synonyms, wikidataIDs, wikidataURL, wikipedia page, image, map of present invasive species.

Link to dictionary: https://github.com/petermr/CEVOpen/blob/master/dictionary/Invasive_species/invasive_plant.xml
 
## Objectives:
- Development of dictionary **plant_invasive** to serve as a tool searching and annotating scientific articles
- Testing of getpapers; a web scrapper for open-source scientific literature and using it for the creation of a corpus "invasive"
- Running a dictionary-based search within the created corpus and drawing relationships between plants and country.
## things you have done 

 - Created a SPARQL Query by using values.
Link: [Invasive Species](https://query.wikidata.org/#%23%23%20Selecting%20the%20prefered%20label%0A%23%23%20Selecting%20the%20prefered%20label%0ASELECT%20%2a%20WHERE%20%7B%0A%20%20VALUES%20%3Fitem%20%7B%0A%20%20%20%20%0A%20%20%20%20wd%3AQ2716675%0A%20%20%20%20wd%3AQ161114%0A%20%20%20%20wd%3AQ310961%0A%20%20%20%20wd%3AQ690645%0A%20%20%20%20wd%3AQ148882%0A%20%20%20%20wd%3AQ87583978%0A%20%20%20%20wd%3AQ3142116%0A%20%20%20%20wd%3AQ2717256%0A%20%20%20%20wd%3AQ693409%0A%20%20%20%20wd%3AQ332469%0A%20%20%20%20wd%3AQ35905%0A%20%20%20%20wd%3AQ15228001%0A%20%20%20%20wd%3AQ3013277%0A%20%20%20%20wd%3AQ271582%0A%20%20%20%20wd%3AQ141416%0A%20%20%20%20wd%3AQ2717688%0A%20%20%20%20wd%3AQ2707027%0A%20%20%20%20wd%3AQ2716094%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%0A%20%20%20%20%3Fitem%20rdfs%3Alabel%20%3FitemLabel%3B%0A%20%20%20%20%20%20skos%3AaltLabel%20%3FitemAltLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3FitemDescription.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22hi%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Fhindialtlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FhindiLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Fhindi.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22ta%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Ftamilaltlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FtamilLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Ftamil.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22es%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Fesaltlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FesLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Fes.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22fr%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Ffraltlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FfrLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Ffr.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22de%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Fdealtlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FdeLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Fde.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22zh%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Fzhaltlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FzhLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Fzh.%0A%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22ur%22.%0A%20%20%20%20%3Fitem%20skos%3AaltLabel%20%3Furaltlabel%3B%0A%20%20%20%20%20%20rdfs%3Alabel%20%3FurLabel%3B%0A%20%20%20%20%20%20schema%3Adescription%20%3Fur.%0A%20%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fwikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fen.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fhiwikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fhi.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Ftawikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fta.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Feswikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fes.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Ffrwikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Ffr.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fdewikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fde.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fzhwikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fzh.wikipedia.org%2F%3E%20%7D%0A%20%20OPTIONAL%20%7B%20%3Furwikipedia%20schema%3Aabout%20%3Fitem%3B%20schema%3AisPartOf%20%3Chttps%3A%2F%2Fur.wikipedia.org%2F%3E%20%7D%0A%7D)

## Methods and Methodology:

# Getpapers:
- `getpapers` is a simple, powerful tool for querying repositories of scholarly articles using a simple one-line command.
- It collects all freely available research papers in full text and xml format to your local machine.
### Retrieving papers from EUPMC using ` getpapers `
- **Query code:** ` getpapers -q "(invasive plant species)" -k 100 -x -o invasive -f invasive/log.txt `
- The command getpapers will initiate the process and -q refers to query which is to be searched. The query is entered in inverted commas as is done in "(invasive plant species) AND (essential oil)". The next element is -o which refers to output directory and the parameter that follows it in the name of the directory which is invasive in our case. Then, -x -p corresponds to xml and pdf files to be included in our search and -k 100 limits our search to 100 files omly.
- getpapers used to create corpus "invasive" of plant invasive species.

**General code syntax**: ````getpapers -q <"project  title "> -o <file name> -x<xml> -p<pdf> -k <number of papers requied>````

# ami: 
- ami is a framework for gathering, searching, transforming scholarly publications, oriented towards STEM (Science, technology, Engineering, Medicine, Mathematics).

# ami section:
Ami section which is used to section the research papers into the front, body, back ,floats and groups. Sectioning of downloaded files will create a tree structure for us which will help in exploring the content of the file. Sectioning done using section function of ami .Which runs on command prompt.

**General code syntax**: `ami -p <cproject> section`

**Query code**:

                ami –p Invasive_species section

# ami search: 
Ami search which search and analysis the terms in your project repository and gives the frequency is terms and the histogram of your corpus.

**General code syntax**: `ami –p <cprooject><directory> search –dictionary <path>`

**Query code**:

                ami -p Invasive_species search --dictionary invasive_plant

# Search_lib:
For search_lib, download PAPERS into PROJECTS , find SECTIONS and index with (DICTIONARIES and/or PATTERNS) into a searchable KNOWLEDGEBASE and analyse for new INSIGHTS.

**General code syntax**: `python search_lib.py --dict --sect --proj`

Link for search_lib result (Tester 3- Kanishka Parashar): https://github.com/petermr/openDiagram/wiki/Test-Report-for-Search_lib

## Result and Discussion
#### Result of getpapers.
- Collected freely available paper from EUROPMC. Once command executive.

![image](https://user-images.githubusercontent.com/77184334/123834757-67988c00-d925-11eb-864a-55dc4cd65015.png)

Figure: Showing output of getpapers.

#### Result of AMI section
- Result of ami section. It sections the papers in directory.

![image](https://user-images.githubusercontent.com/77184334/123835754-8d726080-d926-11eb-98ae-b785c56508d3.png)

Figure: OUTPUT of "ami-section"

#### Result of AMI search
-Results are in the form of table , histogram and in the each folder results.

![image](https://user-images.githubusercontent.com/77184334/123541581-ebeee180-d762-11eb-9df0-044bd3f263d0.png)

Figure: OUTPUT of AMI search in table with frequency.

![image](https://user-images.githubusercontent.com/77184334/123837525-93694100-d928-11eb-853d-de3a9758c1dc.png)
![image](https://user-images.githubusercontent.com/77184334/123839886-49358f00-d92b-11eb-85ab-3bc2feba740d.png)

Figure: Plot of .SVG file.


# Summary

State of Dictionary         | content              |
|-------------------------------|-------------------------------|		
entry |	831 |
term |	470 |	
synonym | 1340 |	
wikidataID | 463 |	
Map |	19 |
wikipediaPage |	401 |	
taxon_name |	916 |	
taxon_common_name | 460 |	
image |	639 |
map |	19 |	
language (Non-english) |	Chinease, Portugese,Swedish, Cebuano, Spanish, German, Urdu, Bohemian |	
Name|	1383|	
wikidataURL |	460 |	
		
Searching with dictionary     |	content    | link    |	
|-----------------------------|---------------|-----------------|
test corpus (corpora used) |	100 papers |	https://github.com/petermr/CEVOpen/tree/master/minicorpora/invasive |
example of search commands: |	ami -p invasive sections, ami -p invasive search --dictionary invaisve_plant.xml |	
brief tutorial on how to search with your dictionary |	https://github.com/petermr/CEVOpen/wiki/Miniproject:-Invasive-species |	
use of dictionary |	demonstration that other collegues can and have used your dictionary:Radhu. |
analysis of outputs |	United states has seen highly invasion followed by Europe and China.	|
analysis of result |	https://github.com/petermr/CEVOpen/wiki/Mini-Project:-%E2%80%9CSemantic-analysis-of-the-literature-on-Plant-Invasive-Species%E2%80%9D |	
		
state of report   |	content   |
|----------------|-----------------|	
methods section	 |https://github.com/petermr/CEVOpen/wiki/Mini-Project:-%E2%80%9CSemantic-analysis-of-the-literature-on-Plant-Invasive-Species%E2%80%9D#chapter-5- methodology |	
results section |	https://github.com/petermr/CEVOpen/wiki/Mini-Project:-%E2%80%9CSemantic-analysis-of-the-literature-on-Plant-Invasive-Species%E2%80%9D#chapter-6- result and discussion |	


