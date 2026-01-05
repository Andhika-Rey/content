# Natural Language Processing
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Kecerdasan Artifisial untuk Sains Data
**Code:** 01104
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** nlp, text processing, word embeddings, word2vec, sentiment analysis, transformers, bert

---

## 1. Pendahuluan

```
NATURAL LANGUAGE PROCESSING (NLP)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU NLP?                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "A field of AI that enables machines to UNDERSTAND,           │   │
│  │   INTERPRET, and GENERATE human language"                      │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │   HUMAN LANGUAGE                    MACHINE                ││   │
│  │  │                                                            ││   │
│  │  │   "Saya suka film ini!"    ──NLP──► [POSITIVE 😊]         ││   │
│  │  │   "What is AI?"            ──NLP──► [Answer: AI is...]    ││   │
│  │  │   "Translate to English"   ──NLP──► "I love this movie!"  ││   │
│  │  │   "Summarize this article" ──NLP──► [Summary]             ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NLP APPLICATIONS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Chatbots & Virtual Assistants (Siri, Alexa)               │   │
│  │  • Machine Translation (Google Translate)                     │   │
│  │  • Sentiment Analysis (Review/Opinion mining)                 │   │
│  │  • Text Summarization                                          │   │
│  │  • Question Answering                                          │   │
│  │  • Named Entity Recognition                                    │   │
│  │  • Spam Detection                                              │   │
│  │  • Search Engines                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami text preprocessing untuk NLP                              │
│  • Menguasai Word Embeddings (Word2Vec, GloVe)                        │
│  • Mampu mengimplementasikan Sentiment Analysis                       │
│  • Memahami pretrained language models (BERT, GPT)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Text Preprocessing

```
TEXT PREPROCESSING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY PREPROCESSING?                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Raw text is NOISY and UNSTRUCTURED                            │   │
│  │  Preprocessing converts text into clean, usable format        │   │
│  │                                                                  │   │
│  │  "I LOVE this movie!! It's AMAZING... 🎬"                      │   │
│  │           ↓  PREPROCESSING                                     │   │
│  │  ["love", "movie", "amazing"]                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PREPROCESSING PIPELINE:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Raw Text                                                       │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │ 1. LOWERCASING                                           │  │   │
│  │  │    "I LOVE NLP!" → "i love nlp!"                        │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │ 2. REMOVE PUNCTUATION & SPECIAL CHARACTERS              │  │   │
│  │  │    "Hello, World!!!" → "Hello World"                    │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │ 3. TOKENIZATION                                          │  │   │
│  │  │    "I love NLP" → ["I", "love", "NLP"]                  │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │ 4. STOPWORD REMOVAL                                      │  │   │
│  │  │    ["I", "love", "the", "movie"] → ["love", "movie"]    │  │   │
│  │  │    Stopwords: the, is, a, an, in, on, at, ...           │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │ 5. STEMMING / LEMMATIZATION                              │  │   │
│  │  │    Stemming: "running" → "run", "better" → "better"     │  │   │
│  │  │    Lemmatization: "running" → "run", "better" → "good"  │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  Clean Tokens                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON IMPLEMENTATION:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import nltk                                                    │   │
│  │  from nltk.tokenize import word_tokenize                       │   │
│  │  from nltk.corpus import stopwords                             │   │
│  │  from nltk.stem import WordNetLemmatizer, PorterStemmer       │   │
│  │  import re                                                      │   │
│  │                                                                  │   │
│  │  def preprocess(text):                                         │   │
│  │      # Lowercase                                               │   │
│  │      text = text.lower()                                       │   │
│  │                                                                  │   │
│  │      # Remove punctuation                                      │   │
│  │      text = re.sub(r'[^\w\s]', '', text)                      │   │
│  │                                                                  │   │
│  │      # Tokenize                                                │   │
│  │      tokens = word_tokenize(text)                              │   │
│  │                                                                  │   │
│  │      # Remove stopwords                                        │   │
│  │      stop_words = set(stopwords.words('english'))             │   │
│  │      tokens = [t for t in tokens if t not in stop_words]      │   │
│  │                                                                  │   │
│  │      # Lemmatize                                               │   │
│  │      lemmatizer = WordNetLemmatizer()                          │   │
│  │      tokens = [lemmatizer.lemmatize(t) for t in tokens]       │   │
│  │                                                                  │   │
│  │      return tokens                                             │   │
│  │                                                                  │   │
│  │  text = "I am loving these amazing movies!"                    │   │
│  │  print(preprocess(text))                                       │   │
│  │  # ['loving', 'amazing', 'movie']                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Text Representation

```
TEXT REPRESENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HOW TO CONVERT TEXT TO NUMBERS?                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Machine learning needs NUMERICAL input                        │   │
│  │  Text must be converted to vectors/numbers                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  1. BAG OF WORDS (BoW):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Count frequency of each word                                  │   │
│  │                                                                  │   │
│  │  Documents:                                                     │   │
│  │  Doc1: "I love machine learning"                               │   │
│  │  Doc2: "I love deep learning"                                  │   │
│  │                                                                  │   │
│  │  Vocabulary: [I, love, machine, learning, deep]                │   │
│  │                                                                  │   │
│  │  ┌────────┬───┬──────┬─────────┬──────────┬──────┐             │   │
│  │  │        │ I │ love │ machine │ learning │ deep │             │   │
│  │  ├────────┼───┼──────┼─────────┼──────────┼──────┤             │   │
│  │  │ Doc1   │ 1 │  1   │    1    │    1     │  0   │             │   │
│  │  │ Doc2   │ 1 │  1   │    0    │    1     │  1   │             │   │
│  │  └────────┴───┴──────┴─────────┴──────────┴──────┘             │   │
│  │                                                                  │   │
│  │  Pros: Simple                                                  │   │
│  │  Cons: Loses word order, no semantics                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. TF-IDF (Term Frequency - Inverse Document Frequency):             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Weight words by importance:                                   │   │
│  │  • TF: How often word appears in document                     │   │
│  │  • IDF: How rare word is across documents                     │   │
│  │                                                                  │   │
│  │  TF-IDF = TF × IDF                                              │   │
│  │                                                                  │   │
│  │  TF(t,d) = count(t in d) / total words in d                   │   │
│  │  IDF(t) = log(N / docs containing t)                          │   │
│  │                                                                  │   │
│  │  Example:                                                       │   │
│  │  • "the" appears often but in ALL docs → low IDF → low score  │   │
│  │  • "quantum" appears rarely → high IDF → high score           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.feature_extraction.text import CountVectorizer   │   │
│  │  from sklearn.feature_extraction.text import TfidfVectorizer  │   │
│  │                                                                  │   │
│  │  docs = ["I love machine learning",                           │   │
│  │          "I love deep learning",                              │   │
│  │          "Deep learning is amazing"]                            │   │
│  │                                                                  │   │
│  │  # Bag of Words                                                 │   │
│  │  bow = CountVectorizer()                                       │   │
│  │  bow_matrix = bow.fit_transform(docs)                          │   │
│  │  print(bow.get_feature_names_out())                            │   │
│  │  print(bow_matrix.toarray())                                   │   │
│  │                                                                  │   │
│  │  # TF-IDF                                                       │   │
│  │  tfidf = TfidfVectorizer()                                     │   │
│  │  tfidf_matrix = tfidf.fit_transform(docs)                      │   │
│  │  print(tfidf_matrix.toarray())                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Word Embeddings

```
WORD EMBEDDINGS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT ARE WORD EMBEDDINGS?                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Dense vector representations of words where SIMILAR words   │   │
│  │   have SIMILAR vectors in a continuous vector space"          │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  ONE-HOT (sparse)          EMBEDDING (dense)              ││   │
│  │  │                                                            ││   │
│  │  │  "king"  = [0,0,1,0,0,0]   "king"  = [0.2, 0.8, -0.3, ...]││   │
│  │  │  "queen" = [0,0,0,1,0,0]   "queen" = [0.3, 0.7, -0.2, ...]││   │
│  │  │                                                            ││   │
│  │  │  Dimension: vocab_size     Dimension: 100-300             ││   │
│  │  │  (huge, sparse)            (small, dense)                 ││   │
│  │  │  No similarity info        Similar words = close vectors ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SEMANTIC RELATIONSHIPS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Word embeddings capture SEMANTIC meaning:                     │   │
│  │                                                                  │   │
│  │  king - man + woman ≈ queen                                    │   │
│  │  paris - france + japan ≈ tokyo                               │   │
│  │                                                                  │   │
│  │            ▲ Royalty                                           │   │
│  │            │   ★ king                                          │   │
│  │            │              ★ queen                              │   │
│  │            │                                                    │   │
│  │            │   ★ man                                           │   │
│  │            │              ★ woman                              │   │
│  │            └────────────────────────────► Gender               │   │
│  │                                                                  │   │
│  │  Vector arithmetic reveals relationships!                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WORD2VEC:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Two architectures (Google, 2013):                             │   │
│  │                                                                  │   │
│  │  1. CBOW (Continuous Bag of Words):                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Predict CENTER word from CONTEXT words                │ │   │
│  │     │                                                        │ │   │
│  │     │ Context: "The cat ___ on the mat"                     │ │   │
│  │     │ Predict: "sat"                                        │ │   │
│  │     │                                                        │ │   │
│  │     │ [The][cat]──┐                                         │ │   │
│  │     │             ├──► [HIDDEN] ──► [sat]                   │ │   │
│  │     │ [on][mat]───┘                                         │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. Skip-gram:                                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Predict CONTEXT words from CENTER word                │ │   │
│  │     │                                                        │ │   │
│  │     │ Center: "sat"                                         │ │   │
│  │     │ Predict: ["The", "cat", "on", "the", "mat"]           │ │   │
│  │     │                                                        │ │   │
│  │     │                   ┌──► [The]                          │ │   │
│  │     │                   ├──► [cat]                          │ │   │
│  │     │ [sat] ──► [HIDDEN]├──► [on]                           │ │   │
│  │     │                   ├──► [the]                          │ │   │
│  │     │                   └──► [mat]                          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  Skip-gram: Better for rare words                              │   │
│  │  CBOW: Faster training, good for frequent words               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GloVe (Global Vectors):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Stanford (2014)                                               │   │
│  │  Combines count-based (matrix factorization) + prediction    │   │
│  │  Uses word co-occurrence statistics                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Using Pretrained Embeddings

```
USING PRETRAINED EMBEDDINGS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY PRETRAINED?                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Trained on massive corpora (billions of words)             │   │
│  │  • Better representations than training from scratch          │   │
│  │  • Available for free (GloVe, Word2Vec, FastText)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  USING GENSIM:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import gensim.downloader as api                               │   │
│  │                                                                  │   │
│  │  # Load pretrained Word2Vec                                    │   │
│  │  model = api.load('word2vec-google-news-300')                 │   │
│  │                                                                  │   │
│  │  # Get word vector                                              │   │
│  │  vector = model['computer']                                    │   │
│  │  print(f"Dimension: {vector.shape}")  # (300,)                │   │
│  │                                                                  │   │
│  │  # Find similar words                                          │   │
│  │  similar = model.most_similar('king', topn=5)                 │   │
│  │  # [('kings', 0.71), ('queen', 0.65), ('monarch', 0.64), ...]│   │
│  │                                                                  │   │
│  │  # Word analogy                                                 │   │
│  │  result = model.most_similar(                                  │   │
│  │      positive=['woman', 'king'],                              │   │
│  │      negative=['man']                                          │   │
│  │  )                                                              │   │
│  │  # [('queen', 0.71), ...]                                      │   │
│  │                                                                  │   │
│  │  # Calculate similarity                                        │   │
│  │  sim = model.similarity('cat', 'dog')                         │   │
│  │  print(f"Similarity: {sim:.4f}")  # ~0.76                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EMBEDDING LAYER IN KERAS:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from tensorflow.keras.layers import Embedding                 │   │
│  │  import numpy as np                                            │   │
│  │                                                                  │   │
│  │  # Create embedding matrix from pretrained                    │   │
│  │  embedding_dim = 300                                           │   │
│  │  embedding_matrix = np.zeros((vocab_size, embedding_dim))     │   │
│  │                                                                  │   │
│  │  for word, idx in word_index.items():                         │   │
│  │      if word in model:                                        │   │
│  │          embedding_matrix[idx] = model[word]                  │   │
│  │                                                                  │   │
│  │  # Use in model                                                 │   │
│  │  embedding_layer = Embedding(                                  │   │
│  │      input_dim=vocab_size,                                     │   │
│  │      output_dim=embedding_dim,                                 │   │
│  │      weights=[embedding_matrix],                              │   │
│  │      trainable=False  # Freeze or allow fine-tuning           │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Sentiment Analysis

```
SENTIMENT ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS SENTIMENT ANALYSIS?                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Classify text based on EMOTIONAL TONE or OPINION"           │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  "I love this product!" ──────► POSITIVE 😊                ││   │
│  │  │  "Terrible experience"  ──────► NEGATIVE 😞                ││   │
│  │  │  "It's okay, nothing special" ► NEUTRAL 😐                 ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Applications:                                                  │   │
│  │  • Product reviews analysis                                   │   │
│  │  • Social media monitoring                                    │   │
│  │  • Customer feedback                                           │   │
│  │  • Brand reputation                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPROACH 1: TRADITIONAL ML                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.feature_extraction.text import TfidfVectorizer  │   │
│  │  from sklearn.linear_model import LogisticRegression          │   │
│  │  from sklearn.model_selection import train_test_split         │   │
│  │                                                                  │   │
│  │  # Sample data                                                  │   │
│  │  texts = ["I love this!", "This is terrible", "Amazing!", ...] │   │
│  │  labels = [1, 0, 1, ...]  # 1=positive, 0=negative             │   │
│  │                                                                  │   │
│  │  # Split                                                        │   │
│  │  X_train, X_test, y_train, y_test = train_test_split(         │   │
│  │      texts, labels, test_size=0.2                             │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # TF-IDF vectorization                                        │   │
│  │  tfidf = TfidfVectorizer(max_features=5000)                   │   │
│  │  X_train_tfidf = tfidf.fit_transform(X_train)                 │   │
│  │  X_test_tfidf = tfidf.transform(X_test)                       │   │
│  │                                                                  │   │
│  │  # Train classifier                                            │   │
│  │  clf = LogisticRegression()                                    │   │
│  │  clf.fit(X_train_tfidf, y_train)                              │   │
│  │                                                                  │   │
│  │  # Evaluate                                                     │   │
│  │  accuracy = clf.score(X_test_tfidf, y_test)                   │   │
│  │  print(f"Accuracy: {accuracy:.2f}")                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPROACH 2: DEEP LEARNING (LSTM)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from tensorflow.keras.models import Sequential                │   │
│  │  from tensorflow.keras.layers import Embedding, LSTM, Dense   │   │
│  │  from tensorflow.keras.preprocessing.text import Tokenizer    │   │
│  │  from tensorflow.keras.preprocessing.sequence import pad_sequences│ │
│  │                                                                  │   │
│  │  # Tokenize                                                     │   │
│  │  tokenizer = Tokenizer(num_words=10000)                       │   │
│  │  tokenizer.fit_on_texts(X_train)                              │   │
│  │  X_train_seq = tokenizer.texts_to_sequences(X_train)          │   │
│  │  X_test_seq = tokenizer.texts_to_sequences(X_test)            │   │
│  │                                                                  │   │
│  │  # Pad sequences                                               │   │
│  │  max_len = 100                                                  │   │
│  │  X_train_pad = pad_sequences(X_train_seq, maxlen=max_len)     │   │
│  │  X_test_pad = pad_sequences(X_test_seq, maxlen=max_len)       │   │
│  │                                                                  │   │
│  │  # Build LSTM model                                            │   │
│  │  model = Sequential([                                          │   │
│  │      Embedding(10000, 128, input_length=max_len),             │   │
│  │      LSTM(64, dropout=0.2),                                    │   │
│  │      Dense(32, activation='relu'),                            │   │
│  │      Dense(1, activation='sigmoid')                           │   │
│  │  ])                                                             │   │
│  │                                                                  │   │
│  │  model.compile(optimizer='adam', loss='binary_crossentropy',  │   │
│  │                metrics=['accuracy'])                           │   │
│  │                                                                  │   │
│  │  model.fit(X_train_pad, y_train, epochs=5, batch_size=32,    │   │
│  │            validation_split=0.1)                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Text Classification

```
TEXT CLASSIFICATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COMMON TASKS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Spam Detection: Spam vs Ham                                 │   │
│  │  • Topic Classification: Sports, Politics, Tech, ...          │   │
│  │  • Intent Classification: Buy, Complain, Inquire, ...        │   │
│  │  • Language Detection: English, Indonesian, ...               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CLASSIFICATION PIPELINE:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Raw Text ──► Preprocess ──► Vectorize ──► Classify ──► Label │   │
│  │                                                                  │   │
│  │  "Free money now!"                                              │   │
│  │       │                                                         │   │
│  │       ▼                                                         │   │
│  │  ["free", "money", "now"]                                      │   │
│  │       │                                                         │   │
│  │       ▼                                                         │   │
│  │  [0.3, 0.8, 0.2, ...] (TF-IDF or Embedding)                   │   │
│  │       │                                                         │   │
│  │       ▼                                                         │   │
│  │  Classifier (LR, NB, SVM, NN)                                  │   │
│  │       │                                                         │   │
│  │       ▼                                                         │   │
│  │  "SPAM" ✉️                                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NAIVE BAYES FOR TEXT:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.naive_bayes import MultinomialNB                 │   │
│  │  from sklearn.pipeline import Pipeline                        │   │
│  │                                                                  │   │
│  │  # Create pipeline                                             │   │
│  │  text_clf = Pipeline([                                         │   │
│  │      ('tfidf', TfidfVectorizer()),                            │   │
│  │      ('clf', MultinomialNB())                                 │   │
│  │  ])                                                             │   │
│  │                                                                  │   │
│  │  # Train                                                        │   │
│  │  text_clf.fit(X_train, y_train)                               │   │
│  │                                                                  │   │
│  │  # Predict                                                      │   │
│  │  predictions = text_clf.predict(X_test)                       │   │
│  │                                                                  │   │
│  │  # Evaluate                                                     │   │
│  │  from sklearn.metrics import classification_report            │   │
│  │  print(classification_report(y_test, predictions))            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MULTI-CLASS CLASSIFICATION:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.datasets import fetch_20newsgroups               │   │
│  │                                                                  │   │
│  │  # Load dataset                                                 │   │
│  │  categories = ['alt.atheism', 'comp.graphics', 'sci.med',     │   │
│  │                'soc.religion.christian']                        │   │
│  │  newsgroups = fetch_20newsgroups(subset='train',              │   │
│  │                                   categories=categories)       │   │
│  │                                                                  │   │
│  │  # Train classifier                                            │   │
│  │  from sklearn.svm import LinearSVC                             │   │
│  │                                                                  │   │
│  │  text_clf = Pipeline([                                         │   │
│  │      ('tfidf', TfidfVectorizer(stop_words='english')),        │   │
│  │      ('clf', LinearSVC())                                      │   │
│  │  ])                                                             │   │
│  │                                                                  │   │
│  │  text_clf.fit(newsgroups.data, newsgroups.target)             │   │
│  │                                                                  │   │
│  │  # Predict new text                                            │   │
│  │  new_docs = ["OpenGL is a graphics library"]                  │   │
│  │  predicted = text_clf.predict(new_docs)                       │   │
│  │  print(categories[predicted[0]])  # 'comp.graphics'           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Named Entity Recognition (NER)

```
NAMED ENTITY RECOGNITION (NER)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS NER?                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Identify and classify NAMED ENTITIES in text"               │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  "Apple released the iPhone 15 in California on Sept 12"  ││   │
│  │  │   ─────                  ─────────     ──────────   ───────││   │
│  │  │   ORG                    PRODUCT       LOCATION    DATE   ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ENTITY TYPES:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Entity    │ Description           │ Examples                 │    │
│  │────────────┼───────────────────────┼──────────────────────────│    │
│  │  PERSON    │ People names          │ Joko Widodo, Elon Musk  │    │
│  │  ORG       │ Organizations         │ Google, Telkom, PBB     │    │
│  │  LOC       │ Locations             │ Jakarta, Indonesia      │    │
│  │  DATE      │ Dates/times           │ 17 Agustus, 2024        │    │
│  │  MONEY     │ Monetary values       │ $100, Rp 1.000.000      │    │
│  │  PRODUCT   │ Products              │ iPhone, Tesla Model 3   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  USING SpaCy:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import spacy                                                   │   │
│  │                                                                  │   │
│  │  # Load English model                                          │   │
│  │  nlp = spacy.load("en_core_web_sm")                           │   │
│  │                                                                  │   │
│  │  # Process text                                                 │   │
│  │  text = "Apple CEO Tim Cook announced iPhone 15 in California"│   │
│  │  doc = nlp(text)                                               │   │
│  │                                                                  │   │
│  │  # Extract entities                                            │   │
│  │  for ent in doc.ents:                                         │   │
│  │      print(f"{ent.text}: {ent.label_}")                       │   │
│  │                                                                  │   │
│  │  # Output:                                                      │   │
│  │  # Apple: ORG                                                   │   │
│  │  # Tim Cook: PERSON                                            │   │
│  │  # iPhone 15: PRODUCT                                          │   │
│  │  # California: GPE (Geo-Political Entity)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  USING HUGGING FACE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from transformers import pipeline                              │   │
│  │                                                                  │   │
│  │  ner = pipeline("ner", aggregation_strategy="simple")         │   │
│  │                                                                  │   │
│  │  text = "Elon Musk founded SpaceX in California"              │   │
│  │  entities = ner(text)                                          │   │
│  │                                                                  │   │
│  │  for entity in entities:                                       │   │
│  │      print(f"{entity['word']}: {entity['entity_group']}")     │   │
│  │                                                                  │   │
│  │  # Elon Musk: PER                                               │   │
│  │  # SpaceX: ORG                                                  │   │
│  │  # California: LOC                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Transformer-based NLP

```
TRANSFORMER-BASED NLP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MODERN NLP = TRANSFORMERS:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Pretrained on massive text corpora                         │   │
│  │  • Fine-tune for specific tasks                               │   │
│  │  • State-of-the-art performance                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEY MODELS:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Model   │ Type     │ Best For                                 │    │
│  │──────────┼──────────┼──────────────────────────────────────────│    │
│  │  BERT    │ Encoder  │ Classification, NER, QA                 │    │
│  │  RoBERTa │ Encoder  │ Better BERT (more training)             │    │
│  │  GPT     │ Decoder  │ Text generation                         │    │
│  │  T5      │ Enc-Dec  │ Translation, Summarization              │    │
│  │  XLNet   │ Encoder  │ Long documents                          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  BERT FOR CLASSIFICATION:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from transformers import BertTokenizer                        │   │
│  │  from transformers import BertForSequenceClassification       │   │
│  │  import torch                                                   │   │
│  │                                                                  │   │
│  │  # Load pretrained BERT                                        │   │
│  │  tokenizer = BertTokenizer.from_pretrained('bert-base-uncased')│   │
│  │  model = BertForSequenceClassification.from_pretrained(       │   │
│  │      'bert-base-uncased', num_labels=2                        │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # Tokenize input                                              │   │
│  │  text = "This movie is amazing!"                               │   │
│  │  inputs = tokenizer(text, return_tensors="pt",                │   │
│  │                      padding=True, truncation=True)            │   │
│  │                                                                  │   │
│  │  # Get prediction                                              │   │
│  │  with torch.no_grad():                                         │   │
│  │      outputs = model(**inputs)                                 │   │
│  │      logits = outputs.logits                                   │   │
│  │      predicted_class = torch.argmax(logits, dim=-1).item()    │   │
│  │                                                                  │   │
│  │  print(f"Predicted: {'Positive' if predicted_class else 'Negative'}")│
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEXT GENERATION WITH GPT-2:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from transformers import GPT2LMHeadModel, GPT2Tokenizer      │   │
│  │                                                                  │   │
│  │  tokenizer = GPT2Tokenizer.from_pretrained('gpt2')            │   │
│  │  model = GPT2LMHeadModel.from_pretrained('gpt2')              │   │
│  │                                                                  │   │
│  │  # Generate text                                               │   │
│  │  prompt = "Artificial Intelligence is"                        │   │
│  │  inputs = tokenizer(prompt, return_tensors="pt")              │   │
│  │                                                                  │   │
│  │  outputs = model.generate(                                     │   │
│  │      inputs['input_ids'],                                     │   │
│  │      max_length=50,                                            │   │
│  │      num_return_sequences=1,                                   │   │
│  │      temperature=0.7                                           │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  generated = tokenizer.decode(outputs[0], skip_special_tokens=True)│ │
│  │  print(generated)                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  QUESTION ANSWERING:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from transformers import pipeline                              │   │
│  │                                                                  │   │
│  │  qa = pipeline("question-answering")                           │   │
│  │                                                                  │   │
│  │  context = """                                                  │   │
│  │  Python is a high-level programming language.                 │   │
│  │  It was created by Guido van Rossum in 1991.                  │   │
│  │  Python is widely used for web development and data science. │   │
│  │  """                                                            │   │
│  │                                                                  │   │
│  │  question = "Who created Python?"                              │   │
│  │                                                                  │   │
│  │  result = qa(question=question, context=context)              │   │
│  │  print(f"Answer: {result['answer']}")                         │   │
│  │  # Answer: Guido van Rossum                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Indonesian NLP

```
INDONESIAN NLP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TOOLS FOR BAHASA INDONESIA:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Sastrawi (Stemming/Lemmatization)                          │   │
│  │  2. IndoNLU (Indonesian BERT)                                  │   │
│  │  3. NLTK Indonesian tokenizer                                  │   │
│  │  4. Hugging Face Indonesian models                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SASTRAWI - INDONESIAN STEMMER:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from Sastrawi.Stemmer.StemmerFactory import StemmerFactory   │   │
│  │                                                                  │   │
│  │  factory = StemmerFactory()                                    │   │
│  │  stemmer = factory.createStemmer()                             │   │
│  │                                                                  │   │
│  │  words = ["memakan", "berlari", "kecantikan", "pembelajaran"]  │   │
│  │  for word in words:                                            │   │
│  │      print(f"{word} → {stemmer.stem(word)}")                  │   │
│  │                                                                  │   │
│  │  # memakan → makan                                              │   │
│  │  # berlari → lari                                              │   │
│  │  # kecantikan → cantik                                         │   │
│  │  # pembelajaran → ajar                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INDONESIAN BERT (IndoBERT):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from transformers import AutoTokenizer, AutoModel            │   │
│  │                                                                  │   │
│  │  # Load IndoBERT                                               │   │
│  │  model_name = "indolem/indobert-base-uncased"                 │   │
│  │  tokenizer = AutoTokenizer.from_pretrained(model_name)        │   │
│  │  model = AutoModel.from_pretrained(model_name)                │   │
│  │                                                                  │   │
│  │  text = "Saya sangat menyukai film ini"                       │   │
│  │  inputs = tokenizer(text, return_tensors="pt")                │   │
│  │  outputs = model(**inputs)                                     │   │
│  │                                                                  │   │
│  │  # Get embeddings                                              │   │
│  │  embeddings = outputs.last_hidden_state                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SENTIMENT ANALYSIS INDONESIAN:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from transformers import pipeline                              │   │
│  │                                                                  │   │
│  │  # Indonesian sentiment model                                  │   │
│  │  sentiment = pipeline(                                         │   │
│  │      "sentiment-analysis",                                     │   │
│  │      model="mdhugol/indonesia-bert-sentiment-classification" │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  texts = [                                                      │   │
│  │      "Makanannya enak sekali!",                               │   │
│  │      "Pelayanannya buruk dan lambat",                         │   │
│  │      "Biasa saja, tidak istimewa"                             │   │
│  │  ]                                                              │   │
│  │                                                                  │   │
│  │  for text in texts:                                            │   │
│  │      result = sentiment(text)                                  │   │
│  │      print(f"{text}")                                         │   │
│  │      print(f"  → {result[0]['label']}: {result[0]['score']:.2f}")│ │
│  │                                                                  │   │
│  │  # Makanannya enak sekali!                                     │   │
│  │  #   → positive: 0.98                                          │   │
│  │  # Pelayanannya buruk dan lambat                              │   │
│  │  #   → negative: 0.95                                          │   │
│  │  # Biasa saja, tidak istimewa                                 │   │
│  │  #   → neutral: 0.89                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NLP (Natural Language Processing):                                    │
│  • AI untuk memahami bahasa manusia                                   │
│  • Aplikasi: Chatbot, Translation, Sentiment, QA                     │
│                                                                         │
│  TEXT PREPROCESSING:                                                    │
│  • Lowercasing, Remove punctuation                                    │
│  • Tokenization, Stopword removal                                     │
│  • Stemming/Lemmatization                                             │
│                                                                         │
│  TEXT REPRESENTATION:                                                   │
│  • Bag of Words: Count word frequency                                │
│  • TF-IDF: Weight by importance                                      │
│  • Word Embeddings: Dense semantic vectors                           │
│                                                                         │
│  WORD EMBEDDINGS:                                                       │
│  • Word2Vec (CBOW, Skip-gram)                                        │
│  • GloVe                                                              │
│  • Similar words = close vectors                                     │
│                                                                         │
│  NLP TASKS:                                                             │
│  • Sentiment Analysis: Classify emotion                              │
│  • Text Classification: Categorize document                          │
│  • Named Entity Recognition: Extract entities                        │
│                                                                         │
│  MODERN NLP:                                                            │
│  • Transformer-based: BERT, GPT, RoBERTa                              │
│  • Pretrain + Fine-tune paradigm                                     │
│  • Hugging Face ecosystem                                             │
│                                                                         │
│  INDONESIAN NLP:                                                        │
│  • Sastrawi (stemmer), IndoBERT                                       │
│  • HuggingFace Indonesian models                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan tahapan text preprocessing!

2. Apa perbedaan Bag of Words dan TF-IDF?

3. Jelaskan konsep Word Embedding dan contohnya!

4. Bagaimana Word2Vec Skip-gram bekerja?

5. Implementasikan sentiment analysis dengan TF-IDF + Logistic Regression!

6. Apa itu Named Entity Recognition? Berikan contoh!

7. Jelaskan perbedaan BERT dan GPT!

8. Lakukan analisis sentimen teks Bahasa Indonesia menggunakan Hugging Face!
```

---

## 13. Referensi

1. Jurafsky, D. - Speech and Language Processing
2. Goldberg, Y. - Neural Network Methods for NLP
3. HuggingFace Documentation - huggingface.co

---

## 14. Topik Selanjutnya

**Computer Vision**
- Image Classification
- Object Detection
- Image Segmentation
- CNN Architectures in Practice
