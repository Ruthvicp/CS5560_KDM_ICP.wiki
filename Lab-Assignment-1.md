#### Name : Ruthvic Punyamurtula
#### Class Id : 9

***

#### Source code : https://github.com/Ruthvicp/CS5560_KDM_ICP/tree/master/Lab1
#### Video : https://youtu.be/Ppr0yqyYu6s

***

### Objective
* Report data statistics on the pubmed abstracts
* Perform basic NLP operation on the abstracts and report the results
* Perform valid word filtering and valid medical word filtering

### Step 1 -> Data Collection
First we manually search for seasonal allergies ontology/abstracts in pubmed. After obtaining 10 proper abstracts note down the pubmed ids. Use the program [RetrieveAbstract3.java](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Source/RetrieveAbstracts3.java) to obtain the abstracts in XML format and then further use [XMLReaderForAbstracts4.java](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Source/XMLReaderForAbstracts4.java)
 to convert to textual data

### Step 2 -> Filtering valid words using wordnet

From the collected abstracts, we find the valid words using [WordNet](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Source/SparkOpenIE_WordNET_LDA/src/main/scala/wordnet/WordNetMain.java)
and record the results

Code snippet is shown below

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Documentation/Wordnet_code.JPG)

### Step 3 -> Filtering valid medical words using BioNLP

we will use [BioNLP](https://github.com/Ruthvicp/CS5560_KDM_ICP/tree/master/Lab1/Source/NCBO_BioNLP) source code to obtain the stats based on the format : {bioconcepts, gene, species}
Here I have used gene and species to filter the medical words. The word count here is less than the results obtained using wordnet.

Code snippet is shown below

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Documentation/BioNLP_Code.JPG)

we can also use the bioportal source code, but it requires an api key key to be generated. I have created an account and generated the key to use the bioportal source code

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Documentation/bioportal_account.JPG)

### General Data Statistics

Obtained results are recorded in the table as shown below

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Documentation/General_stat_1.JPG)

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Documentation/General_stat_2.JPG)

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Documentation/General_stat_3.JPG)

### Step 4 -> Basic NLP operations : Tokenization,Lemmatization,POS etc

For the we will be using [CoreNLP](https://github.com/Ruthvicp/CS5560_KDM_ICP/tree/master/Lab1/Source/Tutorial-2-CoreNLP)
to find the details from each abstract

code snippet is given below

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Documentation/CoredNlp_code.JPG)

Obtained results from each abstract are tabulated as given below

![](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Documentation/Abstract12.JPG)

This process is done for all the abstracts and complete results file can be accessed [here](https://github.com/Ruthvicp/CS5560_KDM_ICP/blob/master/Lab1/Documentation/Lab1_Results.docx)

### Conclusion

The total words obtained by wordnet is higher that the words obtained by the bioNlp and all the abstracts mostly have a common gene/species words such as - allergy, rhinitis, seasonal, histamine.
