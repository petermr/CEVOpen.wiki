We are devising Gold Standard for future work on classification and Machine and Learning. As a primer, we are doing a fun activity of manually annotating abstracts of papers in oil26 corpus. Specifically, we are scavenging for mentions of plants, compounds, activity, country and plant part in the papers.

The end result would be a curated `.csv` with stand-off annotation from all annotators. We can, then, compare the annotations to check for agreements.

## Mini-corpus
- oil26 (https://github.com/petermr/openDiagram/tree/master/physchem/resources/oil26)
## Which dictionaries are we working with?
- `activity`
- `eoPlant`
- `plant_part`
- `eoPlant_compound`
- `country`

## Annotators
- Bhavini
- Chaitanya
- Radhu
- Kanishka
- Shweata
- Sagar
- Talha
- Vasant

## Instructions:
- Each one of you will go through individual abstracts, looking for mentions of:
    - plants (Binomial names)
    - Essential Oils (EO) produced
    - the associated activity (antimicrobial, antiseptic, antifungal, and so on)
    - the country in which the plant sample was collected
    - plant part from which the EO was obtained  
- We are, however, not validating whether these terms are present in our dictionaries or not.
- Record your annotations in a `.csv` table. Here is an example:
```

<?xml version="1.0" encoding="UTF-8"?>
<abstract>
 <sec id="st1">
  <title>Background:</title>
  <p>
   <italic>Kundmannia anatolica</italic> Hub.-Mor. is an endemic specie of Apiaceae diversified in Turkey. Several parts of the plant may contain essential oils in different quantity which can be influenced by environmental factors, mainly altitude. The aim of this study was to test whether there is any altitude effect on volatile chemical constituents of essential oil obtained from the fruits of 
   <italic>K. anatolica</italic> growing spontaneously in different altitudes of Lakes Region in Turkey.
  </p>
 </sec>
 <sec id="st2">
  <title>Materials and Methods:</title>
  <p>
   <italic>K. anatolica</italic> was collected in 2015 at different altitudes (400, 820, 1002 and 1560 m) of Lakes Region Turkey. The fruits of the plants were distilled for 3 h using a Clevenger type apparatus according to the British Pharmacopiea (1980). Essential oils of the fruits were collected using hydro distillation method and analyzed by GC-MS/FID.
  </p>
 </sec>
 <sec id="st3">
  <title>Results:</title>
  <p>Essential oil contents of fruits increased by corresponding increase in altitude level. Predominant compounds were a-Pinene (27.87-61.94%) and β-Pinene (24.92-36.46%) of the total oil of 
   <italic>K. anatolica</italic>. Other important compounds were α-Thujene (2.66-8.15%), l-Limonene (1.83-8.23%), α-Phellandrene (1.85-5.01%) and these compounds were higher in low altitudes.
  </p>
 </sec>
 <sec id="st4">
  <title>Conclusion:</title>
  <p>Altitude change affected the terpenoid biosynthesis and oxygenated monoterpenes generally and were greatest when low; while sesquiterpene constituents were greatest at high altitudes. The influence of altitude seems to be an important factor for yielding the chemical profile of 
   <italic>K. anatolica</italic> essential oils. Thus, the location of the plant must be taken into account depending on the intended use.
  </p>
 </sec>
</abstract>
```
Here is the annotation:
|Paper     |plant                   |Country|Plant Part|Plant Compound                                             |Activity |
|----------|------------------------|-------|----------|-----------------------------------------------------------|---------|
|PMC5411863|Kundmannia anatolica X 3|Turkey |Fruits    |a-Pinene, ?-Pinene, ?-Thujene, l-Limonene,  ?-Phellandrene |
|          |                        |       |          |                                                           |
|          |                        |       |          |                                                           |         |


@PMR: I'm not sure whether we should include monoterpenes and sesquiterpene as compounds.