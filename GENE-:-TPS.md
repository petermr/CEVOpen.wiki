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

1. I used Arabidopsis TPS amino acid sequence and did hmmer search (https://www.ebi.ac.uk/Tools/hmmer/).

   ![hmmer search](https://github.com/sasujadhav1/GitExample/blob/master/p5%20(2).png)

2. Collected Uniprot IDs for 7572 TPS genes from 
   around 115 plant species. I also searched uniprot for terpene synthase and found new 945 TPS genes. After removing 
   duplicates, I have total 8409 TPS genes from 378 species.

3. I have also mapped those Uniprot ids to EMBL/GenBank/DDBJ CDS IDs. 
   [GENE TPS Uniprot IDs for 8409 genes](https://drive.google.com/file/d/1pUwJsLAv-0sL46wgS7SjOyFBGi89Uljm/view?usp=sharing)

4. [GENE TPS-7463Mapped CDS IDs](https://drive.google.com/file/d/1re_HTYRdeYVdpFtQllCAzjhISESilFAp/view?usp=sharing)

5. [TPS 6881 mapped GENE NAMES](https://drive.google.com/file/d/1ekdN-kZxdQ0J2rC-aHZcj_Z6a6nCpDL9/view?usp=sharing)

6. Gene name, synonyms, organism name (and ID), protein information, Enzyme Commission number, PFAM domain and Gene ontology 
   (molecular information) was retrieved from Uniprot (https://www.uniprot.org/uploadlists/).
 
   ![uniprot](https://github.com/sasujadhav1/GitExample/blob/master/p6%20(3).png)

7. Gene identifiers are important component of literature. Gene identifier IDs such as AT5G23960 for Arabidopsis (TPS21) are 
   being used in literature. 
   (https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3268506/table/t02_01/) 

8. So, I mapped Primary and secondary identifiers from Phytomine. 
   (https://phytozome.jgi.doe.gov/phytomine/template.do?name=Proteins%20with%20Two%20PFAM%20Domains&scope=all).
   I retrieved Gene identifier IDs for 1607 Genes (around 18 species including for Arabidopsis).

9. Found 7 new plant species from 
   (https://digitalcommons.wustl.edu/cgi/viewcontent.cgi?filename=5&article=9240&context=open_access_pubs&type=additional)

10. From these 7 species and PFAM domain information, I retrieved Gene Identifier IDs for 539 new TPS genes. However, Uniprot IDs are not 
    available for these 528 TPS genes. 

11. Presently, collecting new TPS genes from Phytomine (leftover species), 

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

12. By using above mentioned genome brawsers, I retrieved 3031 genes from 172 species. Dictionary now contain 11981 TPS genes. 
    I have to remove few non TPS (from terzyme).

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
   

