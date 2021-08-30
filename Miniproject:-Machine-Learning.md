# Supervised and Unsupervised Text Classification.
## 1. We created sections using  [`ami3`](https://github.com/petermr/ami3/wiki/ami-section) which look like this 

https://github.com/petermr/openDiagram/blob/master/physchem/resources/oil26/PMC5454990/sections/2_back/0_ack.xml 
```
<?xml version="1.0" encoding="UTF-8"?>
<ack>
 <title>Acknowledgments</title>
 <p>The authors are grateful to CNPq-Programa “Ciências sem fronteiras” (Grant No. 233761/2014-4) for financial support.</p>
</ack>
```

## 2. We have 2 major problem statements:  
- Sections in a substantial number of published scholarly documents aren't labelled with universally [controlled vocabulary](https://en.wikipedia.org/wiki/Controlled_vocabulary) in some journals/publications. PMCID : PMC6015887.  
 ```
<?xml version="1.0" encoding="UTF-8"?>
<fn-group>
 <fn fn-type="financial-disclosure">
  <p>
   <bold>Funding.</bold> This work was supported by the Scientific Research Fund Project of Science and Technology Department of Sichuan Province (Grant Nos. 2016NZ0105, 2017NZ0039, and 2018NZ0010).
  </p>
 </fn>
</fn-group>
 ```
- Read more about [JATS](https://www.xml.com/articles/2018/10/12/introduction-jats/)
- We want to improve our knowledge resource by clustering together similar articles on a paragraph or section basis. E.g. Using unsupervised learning we find out that gas chromatography is a frequently used phrase, we use it as a label to group together other articles that mention gas chromatography. This would involve manually agreeing on the labels. We can extract such labels from the methods section using unsupervised clustering methods. 
- Extract common themes from acknowlodgment statements. At the same time build binary classifiers that can automate the process correctly ('Acknowledgments' is a very broad term and ambiguities may arise even during inter annotator agreement while creating gold standards). This [Plos One article](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7021295/) describes in depth, the complexity of above mentioned problems. 
## 3. Goals 
 - We plan on extracting keywords and phrases using NLTK rake and pke using both supervised and unsupervised learning methods. We create a bag of words and [tf-idf](https://en.wikipedia.org/wiki/Tf%E2%80%93idf ) representation of the entire corpus related to acknowledgment statements. We manually agree on features to be used for phrase matching. 
 - This project is entirely experimental. We want to work with different tools and libraries in python and discover the tools which serves our purpose best. We will start with classic machine learning models e.g SVM's and Bayesian classification. If and only if we we aren't able to acheive the results we desire, we experiment with state-of-the-art technologies such as transformers, LSTM etc. Here's a brief list of libraries that can be used in future :
 1. [Hugging Face](https://github.com/huggingface/transformers) 
 2. [LSTM](https://en.wikipedia.org/wiki/Long_short-term_memory)
 3. [CNN + Doc2vec](https://towardsdatascience.com/multi-class-text-classification-with-doc2vec-logistic-regression-9da9947b43f4#:~:text=Doc2vec%20is%20an%20NLP%20tool,generalizing%20of%20the%20word2vec%20method.&text=Distributed%20Representations%20of%20Sentences%20and,classification%20with%20word%20embeddings%20tutorial) 
 - Create a robust open access knowledge resource for invasive plant species and aromatic plants. 
## 4. Tools: 
 - Scikit-learn clustering models https://scikit-learn.org/stable/modules/clustering.html
 - gensim https://pypi.org/project/gensim/
 - countvectorizer https://www.geeksforgeeks.org/using-countvectorizer-to-extracting-features-from-text/
 - tf-idf https://en.wikipedia.org/wiki/Tf%E2%80%93idf 
 - LDA https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation
 - cosine similarity https://en.wikipedia.org/wiki/Cosine_similarity
 - spacy  https://spacy.io/models#conventions
 - Jupyter Notebook for ease of collaboration, documentation and packaging.  
 ## 5. Methodology : 
 1. Extract features(frequently occuring words) using unsupervised K-means clustering . This is followed by keyphrase extraction using [pke library](https://github.com/boudinfl/pke). 
![Kmeans](https://imgur.com/wDuvavs.png)
 2. Use obtained features and keyphrases to come up with an [xml dictionary](https://github.com/petermr/CEVOpen/blob/master/classification/machine_learning_miniproject/acknowledgment_feature_names.xml) to implement semi supervised sentence level search using spacy's phrase matcher. Usage of weight and number of hits per sentence to retrieve unlabeled acknowledgments. This can be done using [docanalyis](https://github.com/petermr/docanalysis). Basic Instructions : 
1. Change the glob function in [`extract_entities.py`](https://github.com/petermr/docanalysis/blob/main/docanalysis/extract_entities.py) according to your searching and recursion needs. 
```
all_paragraphs = glob(os.path.join(
            output, '*', 'sections', '**', '*method*','[1-9]_p.xml'), recursive=True) 
```
2. Specify the corpus to use for sentence level matching and information retrieval. Also provide [terms.xml](https://github.com/petermr/CEVOpen/blob/master/classification/machine_learning_miniproject/acknowledgment_feature_names.xml) ami xml dictionary to search for given phrases in the documents both at paragraph and sentence level. Use excel to manipulate entities.csv written by docanalysis in working directory. The following script is [`demo.py`](https://github.com/petermr/docanalysis/blob/main/demo.py) 
 ```
import os
from docanalysis import DocAnalysis
ethic_statement_creator = DocAnalysis()
dict_for_entities = ethic_statement_creator.extract_entities_from_papers(
    CORPUS_PATH=os.path.join(
        os.getcwd(), "corpus", "oil186",
    ),
    TERMS_XML_PATH=os.path.join(
        os.getcwd(), "ethics_dictionary", "acknowledgment_feature_names.xml"
    ),
    removefalse=False
)
list_with_orgs = ethic_statement_creator.extract_particular_fields(
    dict_for_entities, 'ORG')
with open('org.text', 'w') as f:
    f.write(str(list_with_orgs))
list_with_gpe = ethic_statement_creator.extract_particular_fields(
    dict_for_entities, 'GPE')
with open('GPE.text', 'w') as f:
    f.write(str(list_with_gpe))

 ```
3. Build a [training data set](https://github.com/petermr/CEVOpen/blob/master/classification/machine_learning_miniproject/acknow_training_dataset.csv) (also known as the gold standard) by manually labelling statements using human intelligence and inference. Acknow vs Not_Acknow label binary classification dataset. 
 4. Build a classifier using support vector machines, multinomialNB naive bayes, random classifier, logistic regression and k nearest neighbors. The code for the same can be found [here](https://github.com/petermr/CEVOpen/blob/master/classification/machine_learning_miniproject/acknowledgments_classifier.ipynb).
 5. Cross validate the classifier by running testing the model on external data (From [oil1000 corpus](https://github.com/petermr/CEVOpen/tree/master/searches/oil1000)). 
 ## 6. Results:
 1. Obtained a scatterplot of dimensionally reduced features using seaborn. Data points for the different categories were separable, overlapping only in very few cases. 
![Scatter Plot ](https://i.imgur.com/2jH6QsX.png)
 2. Performed metric evaluation using different classical machine learning models. Accuracy scores obtained for each model were as follows:
     ``` 
      model_name
      KNeighborsClassifier      0.836013
      LogisticRegression        0.910713
      MultinomialNB             0.985391
      RandomForestClassifier    0.866756
      Name: accuracy, dtype: float64 
     ```
3. Obtained a confusion matrix to evaluate model for false negatives and false positives. 
![Confusion Matrix](https://i.imgur.com/LskBdY3.png)

