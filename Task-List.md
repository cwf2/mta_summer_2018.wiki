## Week Nine

Continue to use fine-grained sampling to explore specific passages. I've added some documentation on how to produce these figures under [[Sampling and Plotting]].

### Battle of Pharsalus (Dr. Forstall)

<img src="https://raw.githubusercontent.com/cwf2/mta_summer_2018/master/plot/lucan_pharsalia.gif" width="400">
<ul>
<li><a href="https://raw.githubusercontent.com/cwf2/mta_summer_2018/master/plot/lucan_pharsalia.gif">animated gif</a></li>
<li><a href="https://raw.githubusercontent.com/cwf2/mta_summer_2018/master/plot/lucan_pharsalia.pdf">plain pdf</a></li>
</ul>

### Dream sequences? (Alex)

## Week Eight

### Goals 

Explore finer-grained scene-plotting by exploiting multiple offsets.

### Tasks

1. Make the graphing functions easier to use (Dr. Forstall)

   - Ideally, we want to be able to produce various graphs interactively, in iPython / Spyder.
   - It would also be nice to script batch runs, e.g. over a range of offsets.

2. Examine a sliding window of 30 consecutive lines over the course of a single scene (Alex)

   - When does a difference of 5 lines make the sample position jump rapidly around the graph?
   - When, on the other hand, do a series of samples fall close together on the graph?
   - As the scene begins, develops, ends, how does the location change on the graph?
   - What other thematic material do we find in a given neighbourhood?


## Weeks Six and Seven

- Fill in later

## Week Five (Canada Day Holiday)

### Goals

- Figure out why our Python pipeline produces different results from the [earlier R pipeline](https://github.com/cwf2/type-scenes-jdmdh).

- Start building training dataset.

### Tasks

Manually compare lemmata from the two experiments (Alex)

 - I've exported the first 100 lines of each poem from both projects. I'll email them to you; you can also access them through either of the following links
   - [raw text files](https://drive.google.com/drive/folders/1RCpt122-wSZVbPeREOLYbC3DHuCO6FAl?usp=sharing) via Google Drive
   - [zipped folder](https://mountallison-my.sharepoint.com/:u:/g/personal/cforstall_mta_ca/ESBZfcpR_4dOmwYHGz0NmW4BSFmNPNymM10ZhE5T4iUnpA)
 - Format:
   - Each file gives comma-separated lemmata, line by line
   - lines are numbered for easier spotting of surplus/missing lines
 - Compare each author (e.g. `lucan_r.txt` and `lucan_py.txt`)
   - we expect small differences in the lemmatization, but look for...
   - significant patterns in the differences between the two programs
   - large discrepancies in number of lemmata
   - weird lemmata or obvious mistakes in lemmatization 

Skim through the epics and record type scene locations (Alex)

- Skim the epics, noting occurrences of just one or two given scene types
   - I suggest working with dining scenes; they should be easy to spot
   - You might want to include (or treat separately) sacrifices, since they often involve eating
- Record the following, (e.g. in a spreadsheet or text file, or your notebook if you prefer)
   - author
   - location (line number if available, otherwise page number in specific edition)
      - scene start
      - scene end
   - how sure you are of the classification
      - maybe use a 1-5 scale
      - or just 'sure' and 'maybe' if that's easier
   - (brief) note on what's happening
      - e.g. “feasting at Dido's palace,” “oxen of the sun,” “Thyestes' banquet”, etc.
- You can see an example here
   - [Tempests and Battles](https://docs.google.com/spreadsheets/d/1wP2_EJmA4Nz0MtR1dJYuQOt6xfnsEwRfSjExLz_yztA/edit?usp=sharing) via Google Sheets
   - it's in French, but pretty easy to parse
   - aim to add notes to each entry, if possible -- the example is a bit spotty with notes

***

## Week Four

### Goals
By the end of this week, I want the pipeline working smoothly up through the sampling stage, with placeholders for remaining steps:
  - dimensionality reduction
  - clustering
  - plotting

Ideally, those placeholders will be at least minimally-functioning.
We need to compare the results we're getting from the results of [cwf2/type-scenes-jdmdh](https://github.com/cwf2/type-scenes-jdmdh), and if they seem to be radically different, double-check that the steps are the same.

### Tasks
1. Get pipeline working smoothly (Alex)
   - Play with the newly-streamlined pipeline and see how it works
   - Add [`requirements.txt`](https://pip.readthedocs.io/en/1.1/requirements.html)
   - Add detailed instructions to `README`
   - Test a clean install ([vagrant](https://www.vagrantup.com)? [venv](https://docs.python.org/3/tutorial/venv.html)? both?)
2. Compare with old results from [cwf2/type-scenes-jdmdh](https://github.com/cwf2/type-scenes-jdmdh) (Dr. Forstall?)
   - go back over the R code and write out the steps
   - esp. look at R-based feature extraction
3. Explore systematic sampling across offsets, sizes (Alex?)
   - do one (or both) of the following
      - modify `sample.py` to (optionally) concatenate samples from a series of offsets
      - write a wrapper script to call `sample.py` with a series of different params 
4. Try different feature sets (Dr. Forstall)
   - unlemmatized tokens
   - additional [Gensim transformations](https://radimrehurek.com/gensim/tut2.html)
      - TFIDF weights
      - LSI
      - doc2vec?
   - CLTK-based?
5. First crack at clustering...?
   - apply k-means with `k` = number of authors
   - figure out how to compare results of clustering w/ ground-truth
      - Adjusted Rand Index?


***


## Week Three

### Goals
By the end of the day on Friday, I want to be able to visualize authorial differences. We should see good separation by author in [step 9](https://github.com/cwf2/mta_summer_2018/wiki/Pipeline#9-visualization) of the [[Pipeline]].

### Tasks
- Integrate Alex's sampling code into master

   - Remember the basic **git workflow**

     ```bash
     # show all locally modified files
     git status

     # pick and choose files to add to the next snapshot
     git add bin/my_script.py
     git add conf/some_other_file.json

     # confirm that the right files are *staged* before you commit
     git status

     # take the snapshot, add a useful description
     git commit -m "message in imperative mood: e.g., refactor lemmatization code"

     # pull any new changes from `origin` and `upstream`
     #  - if necessary, resolve conflicts locally
     git pull origin master
     git pull upstream master

     # when everything looks good, push to `origin` (your GitHub repo) 
     git push origin master
     ```
   - Finally, browse to your repo on https://github.com and file a **pull request** 

- Refactor and finesse 
   - try to streamline data-download, normalization, tokenization, lemmatization
   - cache processed texts somewhere rational
   - add minimal cli frontend to sampling script so `sample_size`, `offset` can be passed as args
- Add Chris' work on visualization
   - figure out what to do with resulting images
      - i.e. various matplotlib backends for ipython vs. spitting out png...?
- **Update**: bugcheck Perseus XML parsing
   - what's weird about Valerius Flaccus?

***

## Week Two

### Goals
1. Turn each line, currently a string, into a list of lemmata.
2. Turn a list of individual lines in to a list of *n*-line samples.

### Tasks

#### Segment and lemmatize using CLTK
The locally-saved files are lists of lists, each inner list containing **locus** and **verse** for a given line. We want to create new files that transform each line into a list of lemmata. 

> Eventually, we're going use word frequencies to characterize our passages of interest, but we have to take into  account that Latin is a highly-inflected language.
> - We want e.g. *arma* and *armorum* to be tallied together under the lemma *arma*. 
>
> We'll use **CLTK** not only for looking up lemmata, but also for Latin-aware token segmentation:
> - *-que* is a separate word
> - equivalence of j/v
> - etc.

`#TODO`
👉🏻 **Write a new function** that takes `infile` and `outfile` as its arguments. It should then:
- Read the JSON stored in `infile`.
- For each verse line:
   - lowercase
   - tokenize
   - lemmatize
   - remove non-word tokens
- Use the example at https://github.com/cltk/tutorials/blob/master/4%20Lemmatization.ipynb as your model.
- Now save the results in JSON format to `outfile`.

#### Divide into samples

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

***

## Week 1

### Preliminaries

- Go through the tutorials at https://github.com/cltk/tutorials and do as much as you can
- make note of any problems so we can address them
- install any necessary packages
- play around and get used to working with Latin (and maybe Greek) in Spyder

### Task 1: Get the texts

**Goal**: Make a local repository of standard texts for our corpus.

One way to ensure that our texts correspond to editions citable by CTS is to download them from a CTS server. The script `bin/get_texts.py` is designed to download the texts from Perseus and save local copies in a simplified structure as JSON.

 - We're using **MyCapytain** to talk to the CTS API.
 - The CTS URNS are read from `conf/corpus.json`
 - The remote server address and local path for the saved texts are read from `bin/mta_summer_2018.py`

The locally saved texts are lists of `[loc, verse]` pairs, where `loc` stores the human-readable locus and `verse` contains the Latin text of the verse line.