#### Name : Ruthvic Punyamurtula
#### Class Id : 9

***

### Objective
**Create an NLP project for the following tasks using CoreNLP, WordNet and OpenIE.**

### PreProcessing
First we manually search for seasonal allergies ontology/abstracts in pubmed. After obtaining five proper abstracts note down the pubmed ids. Use the program [RetrieveAbstract3.java](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Source/RetrieveAbstracts3.java) to obtain the abstracts in XML format and then futher use parser to convert to textual data. After this, we combine the 5 abstracts data into one file which is [one.txt](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Source/SparkOpenIE_WordNET_LDA/data/pubmed/1.txt).

Now we will be performing the below tasks

* Part-of-speech (POS) tagger
* Named entity recognizer (NER)
* Co-reference resolution system
* Sentiment Analysis
* Word Detection
* Triplet Extraction

### CoreNLP

We will use CoreNLP in the source folder to perform Word detection, POS, NER and co-reference resolution.
source code is as shown below

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Documentation/Core_NLP_Code.JPG)

The sample results of the operation is shown below

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Documentation/Core_NLP_Results.JPG)

### OpenIE

We will use the OpenIE code to perform the triplet extraction as shown below
OpenIE takes each sentence of the input file divides the sentence into subject, predicate and object. We find multiple results for a single sentence, but the one triplet set with highest score (1.0) is expected to be relevant.
![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Documentation/OpenIE_Code.JPG)

Extracted triplets are shown below
ex : (evidence, provides, treatment to rhinitis, 1)
![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Documentation/OpenIE_Results.JPG)

### WordNet

From the collected abstracts, we extract the words. For each word we find the parts of speech and then find the synonyms for each word based on this. From this we will be able to relate the words across all the abstracts to find the necessary information for treating seasonal allergies.

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Documentation/WordNet_Code.JPG)

Wordnet mostly identifies Noun and noun forms as subject and its object. Where as the verb forms of the words are chosen as the predicates.

Obtained word net results are shown below

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Documentation/WordNet_Results1.JPG)

ex : Rhinitis -> allergic, alvotis, arteritis, balenitis
![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Documentation/WordNet_Results2.JPG)


### Optional Task

Use NCBI –BioNLP and Bioportal API, report the differences and uses of both the Bio-medical Term Extractors.
I have used only BioNLP to find the term extractors.

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Documentation/Bio_NLP_Code.JPG)

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/ICP3/Documentation/Bio_NLP_Results.JPG)


