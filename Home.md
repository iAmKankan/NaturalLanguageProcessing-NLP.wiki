# Natural Language Processing
* **Natural language processing (NLP)**: It is the branch of artificial intelligence that helps computers understand, interpret and manipulate human language. 
* NLP draws from many disciplines, including computer science and computational linguistics, in its pursuit to fill the gap between human communication and computer understanding.
## Natural Language Processing can be used for
- Semantic Analysis
- Automatic summarization
- Text classification
- Question Answering
- Some real-life example of NLP is IOS Siri, the Google assistant, Amazon echo.

## Main approaches in NLP

* In order to comprehend and interpret human language, NLP adopts 3 essential approaches to execute NLP tasks.
* All the 3 approaches are well-recognized and are widely used across numerous segments. 
* The evolutionary approaches have standalone benefits and continue to aid NLP task to deliver best results.

**1. Rule-Based Approach:**
    
   - Regular expressions
   - Context-free grammars

A rule-based approach is perfect to acquire a specific language phenomenon: it efficiently decodes the linguistic relationship between words to translate the sentence.

* It is easily achieved through focus on pattern-matching or parsing.
* It can be counted as the ‘fill in the blanks’ method.
* It offers high performance cases when used specifically but fails to impress when generalized.

Hence, it’s vital to make a good choice for query analysis that’s meant to perform.

**2. Machine Learning or ‘Traditional’ Approach:**

Traditional machine learning approach is described by:

* Training data or annotated corpus – one that has a corpus with mark-up.
* Feature engineering – capitalized, singulars, word type, surrounding words, etc.
* A general ML system of a training set or training a model on defined parameters, followed by fitting on test data.
* Applying model to test data or inference which is characterized by finding most probable words, next word, best category, etc.
* ‘Semantic slot filling’ tag the words or tokens which carry meaning to the sentences or translate utterances to logical form.



* Likelihood maximization
* Linear classifiers




**3. Deep Learning**

* Recurrent Neural Networks (RNNs)
*  Convolutional Neural Networks (CNNs)

* This is similar to "traditional" machine learning, but with a few differences:

    * feature engineering is generally skipped, as networks will "learn" important features (this is generally one of the claimed big benefits of using neural networks for NLP)
    * instead, streams of raw parameters ("words" -- actually vector representations of words) without engineered features, are fed into neural networks
    * very large training corpus
 
---
### NLP Terminology is based on the following factors:

* **Weights and Vectors:**
    - TF-IDF,
    - length(TF-IDF, doc),
    - Word Vectors, 
    - Google Word Vectors

* **Text Structure:**
    - Part-Of-Speech Tagging, 
    - Head of sentence,
    - Named entities

* **Sentiment Analysis:**
    - Sentiment Dictionary,
    - Sentiment Entities,
    - Sentiment Features

* **Text Classification:**
    - Supervised Learning, 
    - Train Set, 
    - Dev(=Validation) Set, 
    - Test Set, 
    - Text Features,
    - LDA.

* **Machine Reading:**
    * Entity Extraction, 
    * Entity Linking,
    * dbpedia, 
    * FRED (lib) / Pikes.
---
### Libraries we used for NLP
* We usually use these libraries in NLP, which are:
  * NLTK (Natural language Tool kit)
  * TextBlob
  * CoreNLP
  * Polyglot
  * Gensim
  * SpaCy
  * Scikit-learn
  * And the new one is **Megatron library** launched recently.
