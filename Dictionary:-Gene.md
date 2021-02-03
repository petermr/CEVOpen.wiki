# Owner

Talha

# Collaborators

Giulia

# Dictionary

Gene (`gene`)

# Overview

This dictionary contains the names of genes in plants. It will be used to search paper corpora around terpenes, a class of plant chemical compounds that possess interesting properties for both the plants that make them and us as humans (e.g. pesticide activity, medicinal properties, material properties, etc.). By using this dictionary via `ami search` along with more dictionaries (if needed), will we find out more about the toxicology of terpenes and what part genes play in that?

# Source

## Choice of organisms

I think the following species make sense to include - we are by no means limited to these. It's more of a starting point with species of particular interest (commercial or academic) because of the groups they belong to:

### Algal models

*Chlamydomonas reinhardtii*

*Ostreococcus tauri*

*Penium margaritaceum*

### Non-vascular models

*Physcomitrella patens*

*Marchantia polymorpha*

*Marchantia paleacea*

*Anthoceros agrestis*

### Seedless models

*Selaginella moellendorffii*

*Azolla filiculoides*

### Flowering models

*Arabidopsis thaliana*

*Nicotiana benthamiana*

*Medicago truncatula*

*Brachypodium distachyon*

### Crop models

*Oryza sativa*

*Zea mays*

*Solanum lycopersicum*

*Solanum tuberosum*

*Glycine max*

*Triticum aestivum*

*Gossypium hirsutum*

*Hordeum vulgare*

### Medicinal plants

*Papaver somniferum*

*Digitalis purpurea*

*Catharanthus roseus*

*Artemisia annua*

*Cannabis sativa*

### Tree models

*Populus trichocarpa*

*Eucalyptus grandis*

*Eucalyptus globulus*

*Picea abies*

*Picea glauca*

*Pinus taeda*

I took inspiration from this paper for some of these models:
https://europepmc.org/backend/ptpmcrender.fcgi?accid=PMC5068971&blobtype=pdf

In particular, trees might be interesting to explore because of their terpenes and essential oils. Cannabis is also an interesting model which has become very popular as a source of valuable metabolites including terpenes
http://europepmc.org/article/PMC/4740396

## Retrieval of gene names

We can find genes in the major plant genomic databases, which are Phytozome and Ensembl Plants:

https://phytozome-next.jgi.doe.gov/

http://plants.ensembl.org/species.html

I used Phytozome's BioMart. It allows you to select a number of species (I picked 21 for this test, it can be expanded) and export details like gene name, gene description, species name and a whole other lot of details. The data set needs cleaning but I think it could be a good starting point for making a gene dictionary from a list of terms.