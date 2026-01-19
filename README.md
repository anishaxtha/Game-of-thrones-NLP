# Game of Thrones Word2Vec Model

This project demonstrates how to build a **Word2Vec word embedding model** using the Game of Thrones text corpus.  
The model learns semantic relationships between words, allowing for the exploration of word similarity, analogies, and contextual meaning through natural language processing techniques.

The notebook walks through the full pipeline: data loading, preprocessing, model training, and evaluation.


## Project Objectives

- Preprocess raw text data using NLP techniques.
- Train a Word2Vec model using the Gensim library.
- Learn vector representations of words based on their context.
- Explore semantic similarity between characters, places, and concepts from the Game of Thrones universe.


## Tech Stack

- Python  
- Pandas  
- NumPy  
- NLTK  
- Gensim  
- Jupyter Notebook  


## Dataset

The dataset contains text files from the Game of Thrones storyline.  
Each file represents story content that is tokenized into sentences and words for training the Word2Vec model.

## Workflow

### 1. Data Loading
- Read text files from the dataset directory.
- Combine all stories into a single corpus.

### 2. Text Preprocessing
- Sentence tokenization using NLTK.
- Word tokenization and cleaning.
- Removal of unnecessary characters and stopwords.

### 3. Model Training
- Initialize a Word2Vec model with parameters such as window size and minimum word frequency.
- Build vocabulary from the processed text.
- Train the model on the corpus.

### 4. Model Evaluation
- Query similar words using vector similarity.
- Analyze relationships between characters and locations.

## Installation

Clone the repository:

```bash
git clone https://github.com/anishaxtha/Game-of-thrones-NLP.git
cd Game-of-thrones-NLP
