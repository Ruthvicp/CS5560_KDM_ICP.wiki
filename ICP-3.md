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



