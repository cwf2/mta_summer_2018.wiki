Welcome! This repository collects documents, data and code for work on typical scenes in Classical Epic poetry, done over Summer 2018 at Mount Allison University.

## Overview

The overarching goal of this project is to better understand the nature of so-called *type scenes* in Latin Epic:
 - Where do they come from?
 - How do we recognize them?
 - What kinds of effects do they have on the way we read poetry?

### Theory

Our theoretical approach is based on two big concepts: one in the foreground and one in the background.

In the fore: **intertextuality**, the tendency of texts to refer to one another. Intertextuality is important because we assume that the similarity of type scenes is the manifestation of some kind of relationship between the texts. 

In the background lurks **oral formulaic composition**, a process by which long poems can be composed without writing. This is important because our Latin Epic type scenes have a strong relationship to Homer, who composed in this way. It's in the background because the authors we're reading were highly literate, and did not use oral formulaic composition themselves.

### Method

We're going to study this phenomenon using methods from the **Digital Humanities**. We're going to be analysing digital texts of the Latin poetry from the [Perseus Digital Library](https://scaife.perseus.org), using the [Classical Languages Toolkit](http://cltk.org) and [Gensim](https://radimrehurek.com/gensim/index.html).

These tools should help us model some of the complex statistical relationships between words that, taken together, create paragraph-level patterns such as type scenes. In particular, we want to explore whether we can use **word embeddings** to represent the scenes of a Latin poem in a useful way. Then we'll experiment with different ways of **clustering** the scenes to see how well we can match the ways in which human readers classify the scenes.