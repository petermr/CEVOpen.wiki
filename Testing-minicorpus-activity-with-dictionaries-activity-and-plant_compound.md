## **Tester: Radhu Ladani**
***
## Title: 
## Testing minicorpus "activity" with dictionaries "activity" and "plant_compound". 

## Aim of the activity: To identify specific medicinal activity of essential oil compounds.

## Input used: minicorpus "activity" (500 papers related to Medicinal activity and essential oil).

## Programs used: <br/>
             getpapers -q "(medicinal activity) AND (essential oil)" -o eo_activity -x -p -k 500 -f activity/log.txt
             ami –p eo_activity section
             ami -p eo_activity search --dictionary activity eoplant plant_compound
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
![activity](https://user-images.githubusercontent.com/70321942/120888550-6fab2780-c616-11eb-974f-1a97e80d7bfe.PNG)
``FIGURE 4: OUTPUT OF AMI SEARCH IN TABLE WITH FREQUENCY``

``FIGURE 5: PLOT OF .SVG FILE``

![activity_compound](https://user-images.githubusercontent.com/70321942/120888603-cfa1ce00-c616-11eb-912a-414ae1e7103e.PNG)
![compound](https://user-images.githubusercontent.com/70321942/120888816-0cba9000-c618-11eb-9f21-e3b94a9d95f4.PNG)

# Potential Findings:
Carvacrol and Thymol are mainly reported to have anti-microbial and antioxidant activity.

# Problem:
  We wanted to assign specific medicinal activity to essential oil compounds. So we tested minicorpus "activity" with 2 dictionaries named "activity" and "plant_compound". Ami does sectioning of the papers, however unable to give match count section wise. So Ami give query match count totaling from all sections of a paper. We think that if we somehow avoid query match count from introduction and reference sections then we might have more accuracy.