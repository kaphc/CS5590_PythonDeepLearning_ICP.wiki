## ICP-7<br>
## Table of Contents<br>
1. [Extract the following web URL text using BeautifulSoup](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-7#1-extract-the-following-web-url-text-using-beautifulsoup)<br>
2. [Save it in input.txt.](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-7#2-save-it-in-inputtxt)<br>
3. [Apply the following on the text and show output.](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-7#3-apply-the-following-on-the-text-and-show-output)<br>
a.  Tokenization<br>
b. POS<br>
c. Stemming<br>
d. Lemmatization<br>
e. Trigram<br>
f. Named Entity Recognition<br>
4. [Change the classifier in the given code to](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-7#4-change-the-classifier-in-the-given-code-to)<br>
a.  KNeighborsClassifier and see how accuracy changes<br>
b. change the tfidf vectorizer to use bigram and see how the accuracy changes    
TfidfVectorizer(ngram_range=(1,2))<br>
c. Put argument stop_words='english'and see how accuracy changes <br>
## 1. Extract the following web URL text using BeautifulSoup
## 2. Save it in input.txt<br>
create file input.txt.<br>
```
    file = open('input.txt', 'a+', encoding='utf-8')
    return file
```
i. Request the url using urllib.<br>
ii. Get the content using BeautifulSoup and making html.parser as its parameter.<br>
```
    url = "https://en.wikipedia.org/wiki/Google"
    content = urllib.request.urlopen(url)

    soup = BeautifulSoup(content, "html.parser")

    body = soup.find('div', {'class': 'mw-parser-output'})
    file.write(str(body.text))
```
## 3. Apply the following on the text and show output.<br>
Read the text file.<br>
```
    sent = open('input.txt', encoding="utf8").read()
    return sent
```
a. Tokenize the content in the text file where tokenization is the process of replacing sensitive data with unique identification symbols that retain all the essential information about the data without compromising its security.<br>
Tokenize sentence wise and word-wise.<br>
```
    sent_tokens = nltk.sent_tokenize(sent)
    wrd_tokens = nltk.word_tokenize(sent)

    sent_token_count = 0
    for sent_token in sent_tokens:
        sent_token_count += 1
        if sent_token_count < 4:
            print("+++sent_token+++:", sent_token)

    wrd_token_count = 0
    for wrd_token in wrd_tokens:
        wrd_token_count += 1
        if wrd_token_count < 4:
            print("+++word_token+++:", wrd_token)

    return sent_tokens, wrd_tokens
```
c. Stemming is the process of producing morphological variants of a root/base word. Stemming programs are commonly referred to as stemming algorithms or stemmers. A stemming algorithm reduces the words “chocolates”, “chocolatey”, “choco” to the root word, “chocolate” and “retrieval”, “retrieved”, “retrieves” reduce to the stem “retrieve”.<br>
Stemming is done using PorterStemmer(), LancasterStemmer(), SnowballStemmer()<br>
```
    p_stemmer = PorterStemmer()
    l_stemmer = LancasterStemmer()
    s_stemmer = SnowballStemmer('english')

    wrd_token_count = 0
    for wrd_token in wrd_tokens:
        wrd_token_count += 1
        if wrd_token_count < 7:
            print(p_stemmer.stem(wrd_token), l_stemmer.stem(wrd_token), s_stemmer.stem(wrd_token))
```
d. Lemmatization is the process of grouping together the different inflected forms of a word so they can be analysed as a single item. Lemmatization is similar to stemming but it brings context to the words. So it links words with similar meaning to one word.
```
    lemmatizer = WordNetLemmatizer()

    wrd_token_count = 0
    for wrd_token in wrd_tokens:
        wrd_token_count += 1
        if wrd_token_count < 6:
            print("Lemmatizer:", lemmatizer.lemmatize(wrd_token), ",    With POS=a:",
                  lemmatizer.lemmatize(wrd_token, pos="a"))
```
e. In natural language processing, you’ll often work with bigrams and trigrams. If you don’t know what they are yet, fear not, cause the matter is really simple. Bigrams are pairs of consecutive words and trigrams are triplets of consecutive words. Bigrams and trigrams are used to create an approximate model of the language.<br>
```
 sent_token_count = 0
    for sent_token in sent_tokens:
        sent_token_count += 1
        if sent_token_count < 2:
            token = nltk.word_tokenize(sent_token)
            bigrams = list(ngrams(token, 2))
            trigrams = list(ngrams(token, 3))
            print("The text:", sent[:100], "\nword_tokenize:", token, "\nbigrams:", bigrams, "\ntrigrams", trigrams)
```
f. Named entity recognition (NER)is probably the first step towards information extraction that seeks to locate and classify named entities in text into pre-defined categories such as the names of persons, organizations, locations, expressions of times, quantities, monetary values, percentages, etc.  
```
    sent_token_count = 0
    for sent_token in sent_tokens:
        sent_token_count += 1
        if sent_token_count < 2:
            print(ne_chunk(pos_tag(word_tokenize(sent_token))))
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-7/documentation/5.PNG)<br>
## 4. Change the classifier in the given code to<br>
a. KNeighborsClassifierand see how accuracy changes.<br>
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-7/documentation/1.PNG)<br>
```
knn = KNeighborsClassifier(n_neighbors=2)
knn.fit(X_train_tfdif, train_data.target)
```
b. Change the tfidf vectorizer to use bigram and see how the accuracy changes.<br>
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-7/documentation/2.PNG)<br>
```
tfidf_Vect = TfidfVectorizer(ngram_range=(1, 2))
```
c. Put argument stop_words='english'and see how accuracy changes.<br>
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-7/documentation/3.PNG)<br>
```
tfidf_Vect = TfidfVectorizer(stop_words='english')
```
d. Put argument stop_words='english'and TfidfVectorizer.<br>
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-7/documentation/4.PNG)<br>
```
tfidf_Vect = TfidfVectorizer(ngram_range=(1, 2), stop_words='english')
```



