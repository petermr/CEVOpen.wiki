## **OWNER: Radhu Ladani**
***
## Title of the Thesis: 
To build ontologies for annotating scientific literature in order to mine knowledge about the medicinal activity
## Objective:
- Development of Activity dictionary to serve as a tool searching and annotating  scientific articles
- Testing of getpapers; a web scrapper for open-source scientific literature and using it for the creation of a corpus of medicinal activity and essential oils scientific papers
- Running a dictionary-based search within the created corpus and drawing relationships between plant sources and compounds with medicinal activity

## Introduction:
- Creating Dictionary using `getpapers` and `ami` query. [Installation of getpapers & ami](https://github.com/petermr/openVirus/wiki/Documentation-of-getpapers-&-ami) 
- Medicinal plants have been used for many years for therapy and prevention of various human diseases because they have always shown many different biological acitvities (e.g., antimicrobial, antioxidant, anti-inflammatory, anti-cancer). 
- Objective of this Medicinal Activities mini project is to to create a dictionary consisting of activities of essential oil plant. 
## Methods and Methodology:

# Getpapers:
- `getpapers` is a simple, powerful tool for querying repositories of scholarly articles using a simple one-line command.
- It collects all freely available research papers in full text and xml format to your local machine.
- The command getpapers will initiate the process and -q refers to the query which is to be searched. The query is entered in inverted commas as is done in "**(medicinal activity) AND (essential oil)**". The next element is -o which refers to output directory and the parameter that follows it in the name of the directory which is **eo_activity** in our case. Then, -x -p corresponds to xml and pdf files to be included in our search and -k 100 limits our search to 100 files only. 
- getpapers used to create corpus of medicinal activities

**General code syntax**: ````getpapers -q <"project  title "> -o <file name> -x<xml> -p<pdf> -k <number of papers requied>````


**Query code**:

                 getpapers -q "(medicinal activity) AND (essential oil)" -o eo_activity -x -p -k 100 -f activity/log.txt

This helps to build corpus of 92 articles with full text and xml file


# ami: 
- ami is a framework for gathering, searching, transforming scholarly publications, oriented towards STEMM (Science, technology, Engineering, Medicine, Maths).

# ami section:
Ami section which is used to section the research papers into the front, body, back ,floats and groups. Sectioning of downloaded files will create a tree structure for us which will help in exploring the content of the file. Sectioning done using section function of ami .Which runs on command prompt.

**General code syntax**: `ami -p <cproject> section`

**Query code**:

                ami –p eo_activity section

# ami search: 
Ami search which search and analysis the terms in your project repository and gives the frequency is terms and the histogram of your corpus.

**General code syntax**: `ami –p <cprooject><directory> search –dictionary <path>`

**Query code**:

                ami -p eo_activity search --dictionary activity
# Search_lib:
For search_lib, download PAPERS into PROJECTS , find SECTIONS and index with (DICTIONARIES and/or PATTERNS) into a searchable KNOWLEDGEBASE and analyse for new INSIGHTS.

**General code syntax**: `python search_lib.py --dict --sect --proj`

**Query code**:

               python search_lib.py --dict activity --sect introduction --proj activity

               python search_lib.py --dict activity --sect METHOD --proj oil186 


## Result and Discussion: 

# Getpapers:
Collected freely available papers from EUROPMC. Once getpapers command executive.

![Activity_Minicorpus](https://user-images.githubusercontent.com/70321942/115181390-77118280-a0f5-11eb-902d-42f8d99052a3.PNG)

``FIGURE 1: OUTPUT OF getpapers``

# AMI section:
Results of ami section. It sections the papers in the directory.

![ami_section](https://user-images.githubusercontent.com/70321942/115181967-b5f40800-a0f6-11eb-9a11-126e16277ab2.PNG)

``FIGURE 2: OUTPUT OF ami section`

# Ami search:
Results are in the form of table , histogram and in the each folder results.

![Screenshot (578)](https://user-images.githubusercontent.com/70321942/115182491-a4f7c680-a0f7-11eb-894d-ef085a389aac.png)

``FIGURE 4: OUTPUT OF AMI SEARCH IN TABLE WITH FREQUENCY``

![Activity_amiresult](https://user-images.githubusercontent.com/70321942/115182545-c5c01c00-a0f7-11eb-8f20-480aa1c2413d.PNG)

``FIGURE 5: PLOT OF .SVG FILE``

# Search_lib:
Results are in the form of matplotlib graph for activity dictionary with corpus `activity` and `oil186`

![Activity](https://user-images.githubusercontent.com/70321942/115184317-33ba1280-a0fb-11eb-995f-596ef57c6569.PNG) 

``FIGURE 6: OUTPUT OF SEARCH_LIB WITH SECTION INTRODUCTION AND MINICORPUS ACTIVITY``

![oil186(METHOD)](https://user-images.githubusercontent.com/70321942/115185288-2a31aa00-a0fd-11eb-9c7b-5ce27c04fb15.png)

``FIGURE 7: OUTPUT OF SEARCH_LIB WITH SECTION METHOD AND MINICORPUS OIL186``


