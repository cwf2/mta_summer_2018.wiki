## Preliminaries

- Go through the tutorials at https://github.com/cltk/tutorials and do as much as you can
- make note of any problems so we can address them
- install any necessary packages
- play around and get used to working with Latin (and maybe Greek) in Spyder

## Task 1: Get the texts

**Goal**: Make a local repository of standard texts for our corpus.

One way to ensure that our texts correspond to editions citable by CTS is to download them from a CTS server. The script `bin/get_texts.py` is designed to download the texts from Perseus and save local copies in a simplified structure as JSON.

 - We're using **MyCapytain** to talk to the CTS API.
 - The CTS URNS are read from `conf/corpus.json`
 - The remote server address and local path for the saved texts are read from `bin/mta_summer_2018.py`

The locally saved texts are lists of `[loc, verse]` pairs, where `loc` stores the human-readable locus and `verse` contains the Latin text of the verse line.

## Task 2: Segment and lemmatize using CLTK

**Goal**: Turn each line, currently a string, into a list of lemmata.

The locally-saved files are lists of lists, each inner list containing **locus** and **verse** for a given line. We want to create new files that transform each line into a list of lemmata. 

> Eventually, we're going use word frequencies to characterize our passages of interest, but we have to take into  account that Latin is a highly-inflected language.
> - We want e.g. *arma* and *armorum* to be tallied together under the lemma *arma*. 
>
> We'll use **CLTK** not only for looking up lemmata, but also for Latin-aware token segmentation:
> - *-que* is a separate word
> - equivalence of j/v
> - etc.
>
>  Use the example at https://github.com/cltk/tutorials/blob/master/4%20Lemmatization.ipynb as your model.

`#TODO`
👉🏻 **Write a new function** that takes `infile` and `outfile` as its arguments. It should then:
- Read the JSON stored in `infile`.
- For each verse line:
   - lowercase
   - tokenize
   - lemmatize
   - remove non-word tokens
- Now save the results in JSON format to `outfile`.

## Task 3: Divide into samples

**Goal**: Turn a list of individual lines in to a list of *n*-line samples.

The locally-saved files are lists of lines (each line comprising **locus** tag and a further list of **lemmata**). We want to produce from this a list of *samples*, each being a concatenation of lemmata from a fixed number of contiguous lines. 

`#TODO`
👉🏻 **Write a new function** that takes `file`, `sample_size` and `offset` as parameters:
- It should read the JSON stored in `file`, and produce samples of `sample_size` contiguous lines.
- Each sample should be a list of lemmata, concatenating the lemmata for each of the included lines.
- The first full sample should begin after `offset` lines from the start of the poem.
- Any poem-initial or -final “stub” samples should be included.

We're going to experiment with a number of different sampling regimes, varying `sample_size` and `offset` to see how the results change.

## Task 4: Create document-term matrix

**Goal**: Represent the entire corpus as a matrix of term frequencies per sample

We're going to count the number of occurrences of each lemma in each sample, then create a gigantic *matrix*, or table, in which each row is a sample, and each column is a lemma. The value for a given row, column will be the frequency of that lemma in that sample. Most of the cells in this table will be empty, because most words in the corpus don't occur in any given paragraph.

We'll use **Gensim** to do the math for us.

`#TODO`
👉🏻 **Work through the Gensim tutorial, “Corpora and Vector Spaces,” at https://radimrehurek.com/gensim/tut1.html