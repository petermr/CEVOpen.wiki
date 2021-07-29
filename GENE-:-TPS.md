**GENE DICTIONARY:**

1. Vasant and Giulia started Gene dictionary.

2. [eo_Gene in excel](https://drive.google.com/file/d/1UZiEIaEOHJeM_pLGQIeSdfb26HwP-zzZ/view?usp=sharing)

3. This eo_Gene dictionary contain 11951 TPS genes from 483 species.
    
   **TOTAL GENES: 11951**

    **UNIPROT IDs: 8420**

    **GENE IDENTIFIER IDs: 5178**

4. **TPS GENE CLASSIFICATION**
   
   **Monoterpene sythase:   1062**

   **Sesquiterpene sythase: 2273**

   **Diterpene sythase:	   681**

   **Prenyl transferase:   179**
   
   **Triterpenoid synthase: 94**

   **Uncharacterized:	3237**

   **Total above:	7526**

   **Total TPS Genes:	11951**

   **Terpen synthase domain containing protein, Unannotated genome, Species specific terpen:	4425**

   ![TPS Classification](https://github.com/sasujadhav1/Files/blob/main/Picture1.png)



**#Creation of eo_Gene dictionary**

1. I got 7572 UNIPROTKB AC/ID from following links. 

   [UNIPROTKB AC/IDs:Terpene synthase](https://www.genome.jp/dbget-bin/www_bget?pfam:Terpene_synth) 

   [UNIPROTKB AC/IDs:Terpene synthase C](https://www.genome.jp/dbget-bin/www_bget?pfam:PF03936)

   Please find above both combined. 

   [UNIPROTKB AC/ID retrieval for TPS](https://drive.google.com/file/d/1lK4p5Q4ybCo2WfFigxWOmd9ZLWr8c6mM/view?usp=sharing)

2. I also searched **uniprot** for "terpene synthase AND reviewed:yes" and found new 945 TPS genes. After removing duplicates, I have total 
   8409 TPS genes.

3. [GENE TPS UniprotKB AC/IDs for 8409 genes](https://drive.google.com/file/d/1pUwJsLAv-0sL46wgS7SjOyFBGi89Uljm/view?usp=sharing)

6. Gene names, synonyms, organism names (and IDs), protein information, Enzyme Commission number, PFAM domain and Gene ontology 
   (molecular information) was retrieved from Uniprot (https://www.uniprot.org/uploadlists/).
 
   ![uniprot](https://github.com/sasujadhav1/GitExample/blob/master/p6%20(3).png)

7. Gene identifiers are an important component of literature. Gene identifier IDs such as AT5G23960 for Arabidopsis (TPS21) are 
   being used in literature. 
   (https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3268506/table/t02_01/) 

8. So, I mapped Primary and secondary identifiers from Phytomine. 
   (https://phytozome.jgi.doe.gov/phytomine/template.do?name=Proteins%20with%20Two%20PFAM%20Domains&scope=all).
   I retrieved Gene identifier IDs for 1607 Genes (around 18 species including Arabidopsis).

9. Found 7 new plant species from 
   (https://digitalcommons.wustl.edu/cgi/viewcontent.cgi?filename=5&article=9240&context=open_access_pubs&type=additional)

10. From these 7 species and PFAM domain information, I retrieved Gene Identifier IDs for 539 new TPS genes.

11. Collected new TPS genes from 

    Phytomine https://phytozome.jgi.doe.gov/phytomine/begin.do 

    http://www.nipgr.ac.in/terzyme.html

    http://radish.kazusa.or.jp/cgi-bin/keyword.cgi.

    www.rosaceae.org 

    www.solgenomics.net 

    www.citrusgenomedb.org 

    www.pulsedb.org 
    
    https://viggs.dna.affrc.go.jp/ 

    www.cucurbitgenomics.org 

    www.banana-genome-hub.southgreen.fr 

    www.morus.swu.edu.cn 

12. By using above mentioned genome brawsers, I retrieved 3003 genes. Finally, dictionary now contain 11951 TPS genes (8409+539+3003). 

13. TPS Gene distribution in different species

    ![all taxons](https://github.com/sasujadhav1/Files/blob/main/all%20taxons.png)

    ![monocots](https://github.com/sasujadhav1/Files/blob/main/monocot.png)

    ![Dicots](https://github.com/sasujadhav1/Files/blob/main/dicot%201.png)

    ![Dicots](https://github.com/sasujadhav1/Files/blob/main/dicot%202.png)

    ![Gymnosperms and others](https://github.com/sasujadhav1/Files/blob/main/gymno.png)

    ![gene density monocot](https://github.com/sasujadhav1/Files/blob/main/Picture11.png)


14. **Creating eo_Gene dictionary and minicorpus**

    A) **I created txt file containing list of all gene names.**

    B) **I created txt file containing list of all species names and terms such as TPS, TPS1, TPS2 and so on.**

    `amidict -v --dictionary eo_Gene--directory gene --input genee.txt create --informat list --outformats xml` 

    pls find dictionary here 

    [Gene1](https://github.com/sasujadhav1/Files/blob/main/eo_Gene1.xml)

    [eogene](https://github.com/sasujadhav1/Files/blob/main/eo_Gene.xml)

    `getpapers -q "(terpene synthase)" -o corporaTPS -x -p -k 500 -f corporaTPS/log.txt`   downloaded 500 papers

    `getpapers -q "(terpene synthase) AND (characterisation) AND (characterization)" -o corpusTPS -x -p -k 500 -f corporaTPS/log.txt`    
     downloaded around 35 papers

15. Testing eo_Gene dictionary
    
    `ami -p "corporaTPS" section`
    
    `ami -p "corporaTPS" search --dictionary eo_Gene.xml`

18. **eo_Gene1**

    ![Gene](https://github.com/sasujadhav1/Files/blob/main/re.png)

    **eo_Gene**

    ![Gene](https://github.com/sasujadhav1/Files/blob/main/e.png)


19. Difficulties: 

    a) Some papers mention TPS in Vitis vinifera as VvTPS and VviTPS. Some use TPS1 or TPS01.

    b) Gene names are in tables, figures or supplementary files.
   

