**Scoping through TPS Corpus:**

1. **Date 2/8/2021**
   
   I queried https://europepmc.org/ for following searches and got results as:
  
   | Query |Number of hits |
   | --- | --- | 
   | terpene synthase | 4308 |
   | terpene synthase plant|3447|
   | terpene synthase plant volatile|1200|
   | terpene synthase plant TPS|650|                                                
   | terpene synthase TPS plant volatile|376|                                        
   | **terpene synthase TPS plant volatile compounds** |355 (**Research articles 312**) only **188** mention both TPS & compounds|

2. I continued TPS corpus on **Date 3/8/2021, 4/8/2021 and 5/8/2021**

   For **312 papers**, I looked PMCID, Plant, Compound and TPS nomenclature availability.
   
3. **Date 5/8/2021**
   
   Pls find [TPS corpus 312 papers](https://github.com/sasujadhav1/Files/blob/main/TPS%20Goldstandard%20all.csv)

4. **Date 6/8/2021 I continued improving scooping through TPS corpus.

5. **Date 9/8/2021
  
   Pls find [improved TPS corpus 91 papers](https://github.com/sasujadhav1/Files/blob/main/tps%20volatile%20compounds.csv)

6. **Date 10/8/2021 and 11/8/2021

   continued improving scooping through TPS corpus and INYAS presentation slides.

   Out of 312 papers, **only 188** papers mention both TPS and volatile compounds.

7. **Date 16/8/2021**

  Arabidopsis 

  Camellia sinensis

  Cinnamomum

  Citrus 

  Lavandula

  Nicotianna

  Solanum 

  Vitis vinifera

8. INYAS Interns:

   TPS genes for different species.

   [Camellia](https://github.com/sasujadhav1/Files/blob/main/Camellia%20TPS.xlsx)

   [Oryza](https://github.com/sasujadhav1/Files/blob/main/OryzaTPS.xlsx)

   [Malus](https://github.com/sasujadhav1/Files/blob/main/Malus%20TPS.xlsx)

   [Citrus](https://github.com/sasujadhav1/Files/blob/main/Citrus%20TPS.xlsx)

   [Mentha](https://github.com/sasujadhav1/Files/blob/main/mentha%20TPS.xlsx)

   [Vitis](https://github.com/sasujadhav1/Files/blob/main/Vitis%20TPS.xlsx)

   [Zea](https://github.com/sasujadhav1/Files/blob/main/ZEA%20TPS.xlsx)

   Develop corpus "terpene synthase oryza"

   Extract terms from papers.

   Create dictionary and test.

   Prenyltransferases from medicinal plants

   Classify those TPS for each subspecies

   Check if AtTPS1 is related to OsTPS1 or something similar in oryza corpus.
 
5. **Date 18/8/2021
  
   Pls find [TPS volatile corpus 121 papers](https://github.com/sasujadhav1/Files/blob/main/TPS%20volatile%20121%20papers.csv)

6. **Date 19/8/2021
   Created a template for the 5 KARYA projects https://github.com/petermr/CEVOpen/wiki/crop5    

7. **Date 23/8/2021
   I created testtps dictionary

   [testtps](https://github.com/sasujadhav1/Files/blob/main/testtps.xml)

   [full data table testtps](https://github.com/sasujadhav1/Files/blob/main/fulldata%20table.png)

8. **Date 24/8/2021, 25/8/2021 and 26/8/2021
   Extracting volatile compounds from 121 papers (point 9).

   [volatiles from 121 corpus](https://github.com/sasujadhav1/Files/blob/main/volatiles%20from%20suppli%20121%20corpus%20.csv)

9. **Date 24/8/2021, 25/8/2021 and 26/8/2021
   Extracting volatile compounds from 121 papers (point 9)

10. Date 27/8/2021, 30/8/2021 

11. Date 31/8/2021, 1/9/2021 Helping KARYA interns with installation of pygetpapers and ami3. 2/9/2021 meeting. 3/9/2021 Helping NIPGR intern with same.

12. Date 6/9/2021 installing softwares for https://github.com/petermr/crops/tree/main/metadata_analysis
    set up a virtual environment.

    `python -m venv project_env`               creating env

    `project_env\Scripts\activate.bat`            env activation

    (Warning:This Python interpreter is in a conda environment, but the environment has not been activated. 
    Libraries may fail to load. To activate this environment run above command)

    Installed anaconda and then run `C:\Users\user\anaconda3\Scripts\activate base`    
    
    `pip install scispacy`
    
    copy requirements.txt  into sagar jadhav

    Use conda to install and manage different versions of Python

    `conda create --name project_env python=3.6.0`

    `conda activate project_env`

13. Installed python 3.6, pycharm. Metadata analysis script runs but ami3 is not installed on my mac.

14. Installed ami3 on my mac. Set path.

15. Finding species that are highly represented in literature 
    `pygetpapers -q "terpene synthase TPS plant" -o TPS -p -k 650`

****

**In order to run METADATA ANALYSIS script by Shweata, I followed following protocol** 

    Create folder, Open folder into pycharm and run commands or click on **add interpreter**, then click on conda environment, select python 
    3.6, select conda path. Run the commands 

    `conda create --name project_env python=3.6.0`

    `conda activate project_env` 

17. Ran metadata analysis script, 1st ran downloaded papers (`pygetpapers -q "terpene synthase TPS plant" -o TPS -p -k 620`) and shown lxml 
    not installed error. so pip install lxml. Then commented to avoid paper download again. Instead of Citrus, I added TPS. I also uncommented lines 164, 165 and 166.

18. Please, find TPS metadata analysis output [TPS metadata analysis](https://github.com/sasujadhav1/Files/blob/main/tps%20metadata%20analysis.csv)

19. Extract "TPS conatining sentences":
    I used . (dot) in line 144 Shweata script. [words = text.split(".")] and also removed line 175.

20. Please, find **TPS Senetences extraction** [TPS Sentences Extraction](https://github.com/petermr/crops/blob/main/TPS%20sentences_full_search_result.csv)

21. Created TPS pathway dictionaries [TPS pathway](https://github.com/sasujadhav1/Files/blob/main/tpspathway.xml)
    [TPSpathway](https://github.com/sasujadhav1/Files/blob/main/entpspathway.xml)

22. Created dictionary for abbreviations of binomial nomenclature [abbreviation binomial](https://github.com/petermr/crops/blob/main/binomial_abbreviation.csv)

23. [CROP TPS diction](https://github.com/sasujadhav1/Files/blob/main/TPS%20genes.csv)

*****

1. git cloned pyami. set path by running command `open -e .bash_profile`. then copying the following.
   export P2_HOME=/Users/sagar/pyami
   export PATH=$PATH:$P2_HOME/py4ami

2. Install pycharm.  created folder valdict in pyami. add interpreter conda env, python 3.8, select conda path. Run the commands 

    `conda create --name project_env python=3.8.0`

    `conda activate project_env` save. close.

   **Reopen folder**. run `pip install pytest`. run test_pyamidict.py then gave lxml error. `pip install lxml`. run again test_pyamidict.py . then gave py4ami module not found error. then  run `pip install py4ami`. 
Then gave error **ImportError: cannot import name 'AMIDict' from 'py4ami.dict_lib'**.
*****
[TPS enzyme dictionary](https://github.com/petermr/crops/blob/main/TPS_enzyme.xml)

[wiki binomial abbreviation](https://github.com/petermr/crops/blob/main/wiki_binomial_abbreviation.csv)

*****

18/11/2021     Documentation of crops repository.

19/11/2021
 Uploading  corpora  to  crops  repository

 Move the file (folder) you'd like to upload to GitHub into the local directory that was created when you cloned the repository.
Open Terminal.
Change the current working directory to your local repository. `cd crops`
Stage the file for committ to your local repository.  `git add .`
Commit the file that you've staged in your local repository. `git commit -m "Add existing file"`
Push the changes in your local repository to GitHub.com. `git push` give ur username. generate token by going to settings then developer settings. copy token and paste into the password.




