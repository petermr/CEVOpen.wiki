1. I crated essoil minicorpus and tested eo_plant and plant_compound dictionaries.

   `getpapers -q "(essential oil) AND (compound)" -o essoil -x -p -k 500 -f essoil/log.txt` 

   `ami -p "essoil" section`

   `ami -p "essoil" search --dictionary eo_plant.xml`

2. Those full data tables were then sorted based on their detection and those papers were selected which didnt detect any term from dictionary.

3. Those papers were then checked manually. From tables and figures, essential oil plants and compounds were then selected as new term. Dictionaries will 
   be updated. 
   