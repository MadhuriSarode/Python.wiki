**Student ID**: 16294879

**ICP description**: Basic NLP techniques like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model

**Objective**:

1.Check SVM classifier's performance on the dataset

2.Setthe tfidf vectorizer parameter to use bigram and see how the accuracy changes TfidfVectorizer(ngram_range=(1,2))

3.Settfidf vectorizer argumentto use stop_words='english'and see how accuracy changes

**Source code** : https://github.com/MadhuriSarode/Python/tree/main/ICP7

**Video link** : https://drive.google.com/file/d/1kH1r9wji-Dpjx_1kpRQr8nB6iR5NS9DA/view?usp=sharing


***
### 1. Change the classifier in the given source code to SVM and see how accuracy changes
The source code shows the accuracy of the SVM classifier which is 0.91 better than the NB which was 0.77


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_1.png)
![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_2.png)

### 1b.Set the tfidf vectorizer parameter to use bigram and see how the accuracy changes 

Using the ngram range, only unigrams and bigrams are extracted from the input for the output.

![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_3.png)

### 1c. The stopwords are used to fine-tune the accuracy in the below source code.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_4.png)
**Output**
As we can see, the accuracy score increases when ngrams are used and further the accuracy increases more when stop words are used.


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_5.png)

### 2.Extract the following web URL text using BeautifulSoupand save the result in a file “input.txt”. Apply the following on the “input.txt” file 

The following is the data extracted from the URL


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_8.png)


**The following shows the source code for text processing**


2a. **Tokenization** : Data from input file is split into tokens and saved in a text file.


2b. **POS** : Each token's parts of speech is tagged and saved in a text file


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_6.png)

**Tokens output**

Word tokens


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_9.png)

Sentence tokens


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_10.png)

**POS output**

![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_11.png)

2c. **Stemming**: Mapping tokens of words to the same stem


2d. **Lemmatization**: Similar to stemming but it brings context to the words. So it links words with similar meaning to one word


2e. **Trigram**: 3 Tokens together are grouped and saved in the output file.


2f. **Named Entity Recognition**: Tagging tokens and phrase samples with their corresponding entities(Name, Location, Event, Organization, etc.)




![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_7.png)




**Output**


pStemmer output: 


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_12.png)

lStemmer output:


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_13.png)

sStemmer output:


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_14.png)

Lemmatization output:


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_15.png)


Trigrams output:


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_16.png)

Named Entity Recognition output:


![](https://github.com/MadhuriSarode/Python/blob/main/ICP7/Documentation/ICP7_17.png)
