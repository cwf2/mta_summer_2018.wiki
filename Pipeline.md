This is a general outline of the steps we want to take in processing our data. We'll continue to revise and refine this as we go along.

### 1. Getting the data
- download and locally store the original texts

### 2. Preprocesing
- lowercase
- standardize orthography with CLTK's JVReplacer

### 3. Feature extraction I
- tokenize with CLTK WordTokenizer
- lemmatize 
   - for now, with CLTK LemmaReplacer
   - `#TODO` compare alternative lemmatizers
      - James' port of the Tesserae lemmatizer (cltk.semantics.latin.lookup)
      - Patrick's backoff lemmatizer (cltk.lemmatize.latin.backoff)
- further orthographic standardization:
   - create character whitelist (`[a-z0-9-]`)
   - scrub non-whitelisted chars from lemmata

### 4. Feature selection
- get corpus-wide word counts, store locally
- extract list of hapax legomena (for stoplist)
- additional stoplist:
  - extract CLTK stoplist 
  - *or* make our own using *N* MFWs
- save combined stop list locally
- prune stoplist lemmata from the lemmatized texts

### 5. Feature extraction II
- build Gensim dictionary from the pruned, lemmatized texts
- save this dictionary locally

### 6. Sampling
- create samples of `sample_size` lines with offset of `offset` lines
   - each sample should be a list of lemmata
- separately, create a list of corresponding sample metadata:
   - author's name
   - sample_size
   - offset
- check the distribution of sample sizes in lemmata
   - consider pruning outliers, esp. small samples

### 7. Create vector model
- use Gensim dictionary from #5 to convert list of samples into a Gensim 
**corpus**: i.e. table of lemma counts per sample
- optionally calculate TFIDF weights using Gensim

### 8. Dimensionality reduction 
#### Option 1: PCA
- convert Gensim corpus to NumPy matrix
- use scikit-learn (sklearn.decomposition.PCA) to extract first *N* principal components from 
the matrix
#### Try other options using Gensim
- LSI (`TODO`)
- LDA (`TODO`)
- Doc2Vec (`TODO`)

### 9. Visualization
- plot first two principal components using matplotlib
- show each sample as a point, coloured according to author name

## Goals for Week 3
By the end of the day on Friday, I want to be able to visualize authorial differences. We should see good separation by author in step 9.