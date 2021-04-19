#### **Record all results ON THE WIKI**
## **each intern should**
- have one or two dictionaries
- build the dictionary and record  the process ; chapter "how I built dictionary X"
- build a minicorpus for TESTING the dictionary. chapter: "how I used (py)getpapers to build my minicorpus". - The corpus should have many examples of enriched papers. e.g. `getpapers -q "invasive plant species"`
- test the search tools (`ami search` or `search_lib`) with DICTIONARY against MINICORPUS. Inspect results manually. Use sections you are familiar with. record in CSV file. 
- [https://en.wikipedia.org/wiki/False_positives_and_false_negatives](https://en.wikipedia.org/wiki/False_positives_and_false_negatives)
   - True positives. TP The matches I expected
   - False positives . FP Matches that are unexpected/wrong
   - False negatives. FN Matches I expected but not found
   - (True negatives, TN Matches I did not expect and were not found). NOT relevant
- refine your dictionary. e.g. Remove terms that give false positives ; Use synonyms, etc.
- refine your search, e.g. use terms from the dictionary  (`cedrol OR thymol`)
- repeat ... you now have a better minicorpus and better dictionary
- test dictionary against OTHER minicorpora. Does this give more false results?
- develop ways of displaying results (e.g. plots or tables or hyperlinks)
- develop a scientific hypothesis. "do different countries / continents have different chemistry?", "do invasive plant species have different compounds?"
- test the hypothesis. OR
- do a classification. "Can a machine distinguish sections (e.g. intro and method)  by their contents?"
- [https://en.wikipedia.org/wiki/False_positives_and_false_negatives](https://en.wikipedia.org/wiki/False_positives_and_false_negatives)