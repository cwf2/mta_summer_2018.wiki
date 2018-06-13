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

## Task 2: Divide into samples

**Goal**: Turn a list of individual lines in to a list of *n*-line samples.

The locally-saved files are lists of lists, each inner list containing **locus** and **verse** for a given line. We want to produce from this a list of *samples*, each being a string of a fixed number of contiguous lines. 

`#TODO`
👉🏻 **Write a new function** that takes `file`, `sample_size` and `offset` as parameters:
- It should read the JSON stored in `file`, and produce samples of `sample_size` contiguous lines
- The first full sample should begin after `offset` lines from the start of the poem
- Any poem-initial or -final “stub” samples should be included

We're going to experiment with a number of different sampling regimes, varying `sample_size` and `offset` to see how the results change.

## Task 3: Segment and lemmatize the samples

**Goal**: Transform each sample from a paragraph-sized string to a list of dictionary headwords.

We're going to characterize each sample by its word frequencies, but we have to take into account that Latin is a highly-inflected language.
 - We want e.g. *arma* and *armorum* to be tallied together under the lemma *arma*. 

We'll use **CLTK** not only for looking up lemmata, but also for Latin-aware token segmentation:
 - *-que* is a separate word
 - equivalence of j/v
 - etc.

`#TODO`
👉🏻 **Write a new function** that takes a paragraph of Latin text as a single string, and returns a list of lemmata.

 - use the example at https://github.com/cltk/tutorials/blob/master/4%20Lemmatization.ipynb
