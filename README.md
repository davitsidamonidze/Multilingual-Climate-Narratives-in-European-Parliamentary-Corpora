# Multilingual-Climate-Narratives-in-European-Parliamentary-Corpora
Multilingual Climate Narratives in European Parliamentary Corpora: Topic Modeling Energy Transition Discourses, 1990–2025
european-climate-parliament-narratives/

│
├── data/
│   ├── europarl/
│   ├── parlamint/
│   └── sample_data/
│
├── notebooks/
│   ├── 01_preprocessing.ipynb
│   ├── 02_topic_modeling.ipynb
│   ├── 03_network_analysis.ipynb
│   ├── 04_semantic_shift.ipynb
│   └── 05_visualizations.ipynb
│
├── scripts/
│   ├── preprocess.py
│   ├── lda_model.py
│   ├── embeddings.py
│   ├── network.py
│   └── timeline.py
│
├── figures/
│
├── requirements.txt
│

pandas
numpy
gensim
spacy
networkx
matplotlib
seaborn
plotly
scikit-learn
sentence-transformers
pyLDAvis
nltk

import spacy

nlp = spacy.load("en_core_web_sm")

def preprocess(text):
    doc = nlp(text.lower())

    tokens = [
        token.lemma_
        for token in doc
        if token.is_alpha and not token.is_stop
    ]

    return tokens
    from gensim import corpora, models

dictionary = corpora.Dictionary(texts)

corpus = [
    dictionary.doc2bow(text)
    for text in texts
]

lda = models.LdaModel(
    corpus=corpus,
    id2word=dictionary,
    num_topics=20,
    passes=20,
    random_state=42
)

lda.print_topics()
import networkx as nx

G = nx.Graph()

for pair in cooccurrences:
    G.add_edge(pair[0], pair[1])

centrality = nx.betweenness_centrality(G)

print(sorted(
    centrality.items(),
    key=lambda x: x[1],
    reverse=True
))


├── README.md
│
└── LICENSE
