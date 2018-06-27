### Goals
By the end of this week, I want the pipeline working smoothly up through the sampling stage, with placeholders for remaining steps (dimensionality reduction; plotting; clustering).
Ideally, those placeholders will be at least minimally-functioning.
We need to compare the results we're getting from the results of [cwf2/type-scenes-jdmdh], and if they seem to be radically different, double-check that the steps are the same.

### Tasks
1. Get pipeline working smoothly (Alex)
   - Play with the newly-streamlined pipeline and see how it works
   - Add `requirements.txt`
   - Add detailed instructions to `README`
   - Test a clean install (vagrant? virtualenv? both?)
2. Compare with old results from [cwf2/type-scenes-jdmdh] (Dr. Forstall?)
   - go back over the R code and write out the steps
   - esp. look at R-based feature extraction
3. Explore systematic sampling across offsets, sizes (Alex?)
   - do one (or both) of the following
      - modify `sample.py` to (optionally) concatenate samples from a series of offsets
      - write a wrapper script to call `sample.py` with a series of different params 
4. Try different feature sets (Dr. Forstall)
   - unlemmatized tokens
   - TFIDF weights
   - LSI
5. First crack at clustering...?
   - apply k-means with `k` = number of authors
   - figure out how to compare results of clustering w/ ground-truth
      - Adjusted Rand Index?