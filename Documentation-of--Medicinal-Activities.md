## **OWNER: Radhu Ladani**
***
## Introduction:
- Creating Dictionary using `getpapers` and `ami` query. [Installation of getpapers & ami](https://github.com/petermr/openVirus/wiki/Documentation-of-getpapers-&-ami) 
- Medicinal plants have been used for many years for therapy and prevention of various human diseases because they have always shown many different biological acitvities (e.g., antimicrobial, antioxidant, anti-inflammatory, anti-cancer). 
- Objective of this Medicinal Activities mini project is to to create a dictionary consisting of activities for diseases and its drug name in different countries. 
## Methods and Methodology:

# Getpapers:
- `getpapers` is a simple, powerful tool for querying repositories of scholarly articles using a simple one-line command.
- It collects all freely available research papers in full text and xml format to your local machine.
- The command getpapers will initiate the process and -q refers to the query which is to be searched. The query is entered in inverted commas as is done in "**Medicinal Activities**". The next element is -o which refers to output directory and the parameter that follows it in the name of the directory which is **Activity** in our case. Then, -x -p corresponds to xml and pdf files to be included in our search and -k 1000 limits our search to 1,000 files only. 
- getpapers used to create corpus of medicinal activities

General code syntax: ````getpapers -q <"project  title "> -o <file name> -x<xml> -p<pdf> -k <number of papers requied>````


**Query code**:

                 getpapers -q "Medicinal Activities" -o Activity -x -p -k 1000
This helps to build corpus of 951 articles with full text and xml file

# ami: 
- ami is a framework for gathering, searching, transforming scholarly publications, oriented towards STEMM (Science, technology, Engineering, Medicine, Maths).

# ami search: 
Ami search which search and analysis the terms in your project repository and gives the frequency is terms and the histogram of your corpus.

General code syntax: `ami –p <cprooject><directory> search –dictionary <path>`

**Query code**:

                ami -p Activity search --dictionary country --dictionary disease --dictionary drug

# ami section:
Ami section which is used to section the research papers into the front, body, back ,floats and groups. Sectioning of downloaded files will create a tree structure for us which will help in exploring the content of the file. Sectioning done using section function of ami .Which runs on command prompt.

General code syntax: `ami -p <cproject> section`

**Query code**:

                ami –p Activity section

## Result and Discussion: 

# Getpapers:
Collected freely available papers from EUROPMC. Once getpapers command executive.



# Ami search:
Results are in the form of table , histogram and in the each folder results.


# TO-DO
- Add SPARQL Query search
- Search Result of all
