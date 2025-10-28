## EXPERIMENT NO. 2

### 1. AIM
i) Write a program for Sentence Segmentation Techniques.
OR  
ii) Write a program for Word Segmentation using Re and NLTK.

### 2. REQUIREMENTS (Software / Hardware)

Software:
- Python 3.x
- NLTK Library
- Text Editor (VS Code / PyCharm / IDLE)

Hardware:
- A system with minimum 2 GB RAM
- Processor with Python-compatible OS (Windows / Linux / macOS)

### 3. PROGRAM

Program for Sentence and Word Segmentation using NLTK:
```python
# Program for Sentence and Word Segmentation using NLTK

import nltk
from nltk.tokenize import sent_tokenize, word_tokenize

# Download the punkt tokenizer (only needed once)
nltk.download('punkt')

# Input text
text = "Hello Good Morning! Today is my NLP practical and I am very tensed."

# Sentence segmentation
sentences = sent_tokenize(text)
print("Sentence Segmentation:")
print(sentences)

# Word segmentation
words = word_tokenize(text)
print("\nWord Segmentation:")
print(words)
```

(Optionally, for word segmentation using regex, you could use Python's `re` module or `nltk.RegexpTokenizer`.)

### 4. OUTPUT
```
Sentence Segmentation:
['Hello Good Morning!', 'Today is my NLP practical and I am very tensed.']

Word Segmentation:
['Hello', 'Good', 'Morning', '!', 'Today', 'is', 'my', 'NLP', 'practical', 'and', 'I', 'am', 'very', 'tensed', '.']
```

### 5. CONCLUSION
The program successfully performed sentence segmentation and word segmentation using the NLTK library in Python. Sentence segmentation divided the text into meaningful sentences. Word segmentation further broke down sentences into individual words and punctuation marks.

### 6. QUESTIONS

Q1. Split the text into word and sentence segmentation.
- Text: “Hello Good Morning! Today is my NLP practical and I am very tensed.”
- ✅ Output shown above.

Q2. State the library used for sentence segmentation and how to install that library.
- Library Used: nltk (Natural Language Toolkit)
- Installation Command:
```
pip install nltk
```

---

## NOTES / USAGE

- To run these examples you need an internet connection to download NLTK corpora/tokenizers the first time:
```python
import nltk
nltk.download('brown')       # for Brown Corpus example
nltk.download('treebank')    # for Penn Treebank example
nltk.download('punkt')       # for tokenizers used in sentence/word segmentation
```
- Use a Python environment (virtualenv/venv/conda) to keep dependencies isolated.

---

## AUTHOR / CONTACT
Prepared by: kenxsak
