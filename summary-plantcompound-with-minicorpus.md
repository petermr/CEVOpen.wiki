## **OWNER: Talha Hasan**

## creating dictionary
To create this Dictionary using SPARQL query I collect wikidata IDs from the existing dictionary of Eocompound.
-which is A dictionary of 2114 constituent chemical compounds extracted from Essential Oils converted from essoldb1.0.
-Dr. Gitanjali Yadav, Ph.D., Computational Biology Laboratory, NIPGR National Institute of Plant Genome Research, Lecturer, University of Cambridge Dept. of Plant Sciences and Ambarish Kumar are the respective authors for the dictionary.
-Clyde Davies, https://www.chem4word.co.uk/, Peter Murray-Rust, Reader Emeritus in Molecular Informatics, Unilever Centre, Dept. Of Chemistry University of Cambridge, were the contributor and the last update was by Ambarish Kumar.
-https://github.com/petermr/CEVOpen/blob/master/dictionary/eoCompound/work/eoCompound.xml (dictionary link)
##  how it is created
1. Go to [https://www.wikidata.org/wiki/Wikidata:Main_Page](https://www.wikidata.org/wiki/Wikidata:Main_Page) and click on 'Query Service' at the left column. This will redirect you to Wikidata Query Service page where you can create your SPARQL query.
2. Run SPARQL query using following command:

```
## Objective:
- Development of compound dictionary to serve as a tool for searching and annotating  scientific articles
- Testing of getpapers; a web scrapper for open-source scientific literature and using it for the creation of a corpus of plant compound and essential oils scientific papers
- Running a dictionary-based search within the created corpus and drawing relationships between plant compound and essential oils
## Introduction:
- Creating Dictionary using `getpapers` and `ami` query. [Installation of getpapers & ami](https://github.com/petermr/openVirus/wiki/Documentation-of-getpapers-&-ami) 
-## Methods and Methodology:

# Getpapers:
- `getpapers` is a simple, powerful tool for querying repositories of scholarly articles using a simple one-line command.
- It collects all freely available research papers in full text and xml format to your local machine.
- The command getpapers will initiate the process and -q refers to the query which is to be searched. The query is entered in inverted commas as is done in "**(plant compound) AND (essential oil)**". The next element is -o which refers to output directory and the parameter that follows it in the name of the directory which is **plant_compound** in our case. Then, -x -p corresponds to xml and pdf files to be included in our search and -k 100 limits our search to 100 files only. 
- getpapers used to create corpus of medicinal activities

**General code syntax**: ````getpapers -q <"project  title "> -o <file name> -x<xml> -p<pdf> -k <number of papers requied>````


**Query code**:

                getpapers -q "(plant comound) AND (essential oil)" -o essoilcomp -x -p -k 100


This helps to build corpus of 92 articles with full text and xml file


# ami: 
- ami is a framework for gathering, searching, transforming scholarly publications, oriented towards STEMM (Science, technology, Engineering, Medicine, Maths).

# ami section:
Ami section which is used to section the research papers into the front, body, back ,floats and groups. Sectioning of downloaded files will create a tree structure for us which will help in exploring the content of the file. Sectioning done using section function of ami .Which runs on command prompt.

**General code syntax**: `ami -p <cproject> section`

**Query code**:

                ami –p " essoilcomp " section

# ami search: 
Ami search which search and analysis the terms in your project repository and gives the frequency is terms and the histogram of your corpus.

**General code syntax**: `ami –p <cprooject><directory> search –dictionary <path>`

**Query code**:

                ami -p "essoilcomp" search --dictionary plant_compound.xml
## Result and Discussion: 

# Getpapers:
Collected freely available papers from EUROPMC.



``FIGURE 1: OUTPUT OF getpapers``

# AMI section:
Results of ami section. It sections the papers in the directory.



``FIGURE 2: OUTPUT OF ami section``

# Ami search:
Results are in the form of table , histogram and in the each folder results.



``FIGURE 4: OUTPUT OF AMI SEARCH IN TABLE WITH FREQUENCY``


``FIGURE 5: PLOT OF .SVG FILE``


