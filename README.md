# Project Name
Textmining
## Overview
A small project,which  purpose is solely to focus on the ways to work with text files (in this project Star Wars and Mythbusters stories were used as an input)
It includes:
- ngrams analysis
- wordclouds analysis
- clustering analysis
- topic modeling

## Data & Tools
- Python,Jupyter
- nltk,wordclouds,matplotlib,sklearn,pandas

## Results
### WordClouds:
Basically the most often used words in each series.For example in star wars it can be jedi,commander,laser,character names(asokha,voodo,grievous etc) depending on the episode,in the ones related to droids,ofc it is mostly going to be more droid like words and a lot of imperative words to command the droid.In Mythbusters results come out to be fully dependant on the name of the episode,when it goes "No pain no gain" one of the main words is  pain.While in "drive to survive" it is mostly terminology about cars,escape,driving

### Topic Modeling:
This code performs topic modeling on a collection of text documents using three different models:
- LDA (Latent Dirichlet Allocation)
- NMF with Frobenius norm
- NMF with KL-divergence

For each model, it:
- Learns latent topics from text data
- Identifies the most important words per topic
- Determines how strongly each document belongs to each topic

plot_top_words:
So basically the ones in the 'topics' folder are the most common words used across a specific topic it has chosen.For each topic the words it has chosen are different.
- Each subplot = one topic

plot_documents:
And this one ,at the same time,shows the distribution of each topic across the text files:
- Each bar = one document
- Each color segment = topic contribution

### Clustering:
This part of the code performs hierarchical clustering of documents to group similar texts together.
Basically this one shows which documents are closest to each other based off the text provided and connects them

What it does step by step:
- Computes the number of original samples under each merged node
- Builds a linkage matrix with:
- child clusters
- merge distances

Clustering approach 1: Cosine similarity + Ward linkage
Key characteristics:
- Ward linkage minimizes within-cluster variance
- Euclidean distance is applied to similarity-derived space
- Produces compact, well-separated clusters

Clustering approach 2: Euclidean distance + Complete linkage
Key characteristics:
- Complete linkage uses the maximum distance between cluster members
- Produces tighter, more conservative clusters
- Uses a precomputed distance matrix

### Ngrams:
This section performs N-gram analysis on a set of text documents to identify the most frequent word patterns.
Generates unigrams (1-grams) and bigrams (2-grams)
Counts their frequencies
Visualizes the top 5 most common N-grams per document
What happens:
1. Each document is split into individual word tokens
2. Tokens include words and punctuation (default NLTK behavior)
3. Results stored per document
## Example Output
(Optional)
- SQL snippet
- Screenshot of dashboard
- Sample table schema

