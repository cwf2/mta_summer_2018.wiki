Here's the revised workflow that I've been using.

### Generate a set of PCA features, give the trial a name. 

Run `sample.py` with the following parameters:

<table>
<col width="160"><col width="*">
<thead><tr><th>option</th><th>description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><strong>--size</strong> <var>SIZE</var></td>
<td>Create samples of <var>SIZE</var> lines each. Default is <samp>30</samp>.</td>
</tr>
<tr>
<td valign="top"><strong>--offset</strong> <var>OFFSET</var></td>
<td>Skip <var>OFFSET</var> lines before the first sample. Default is <samp>0</samp>.</td>
</tr>
<tr>
<td valign="top"><strong>--step</strong> <var>STEP</var></td>
<td>Move the sample window <var>STEP</var> lines each time. Default is <var>SIZE</var>, i.e., no overlap between samples.</td>
</tr>
<tr>
<td valign="top"><strong>--feature</strong> <var>FEATURE</var></td>
<td>The feature to sample. Default is <samp>lemmata</samp>, and shouldn't need to be changed.</td>
</tr>
<tr>
<td valign="top"><strong>--label</strong>  <var>LABEL</var></td>
<td>A name for this trial, that we can use later to load it for plotting. Default is <samp><var>FEATURE</var>-<var>SIZE</var>-<var>STEP</var>-<var>OFFSET</var></samp>, e.g., <samp>lemmata-30-5-0</samp>.</td>
</tr>
</tbody>
</table>

Examples:

 - From Spyder's console or iPython:  `%run bin/sample.py --step 5`

 - From the command line: `bin/sample.py --step 5`

Either of the above will do a new run of 30-line samples, at 5-line increments, with no offset, using lemmata. It will save the results using the label `lemmata-30-5-0`.

### Plot the run non-interactively

You can create the basic plot by running `plot.py` with a required argument *TRIAL*, corresponding to the label given to your sample set in the previous step.

For example:

 - From Spyder's console or iPython `%run bin/plot.py lemmata-30-5-0`

 - From the command line: `bin/plot.py lemmata-30-5-0`

These will create a PDF plot in the `plot/` directory, e.g., `plot/lemmata-30-5-0.pdf`.

Additional options:

<table>
<col width="160"><col width="*">
<thead><tr><th>option</th><th>description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><strong>--title</strong> <var>TITLE</var></td>
<td>Title for the resulting graph. Default is <var>TRIAL</var>.</td>
</tr>
<tr>
<td valign="top"><strong>--out</strong> <var>FILE</var></td>
<td>Filename for the output image. Default is <samp>plot/<var>TRIAL</var>.pdf</samp></td>
</tr>
<tr>
<td valign="top"><strong>--format<strong> <var>FMT</var></td>
<td>File extension for the image file. Choices are <samp>pdf</samp> or <samp>png</samp>. Default is <samp>pdf</samp>. If <var>FILE</var> is given using the <strong>--out</strong> flag and ends with <samp>.pdf</samp> or <samp>.png</samp>, then <strong>--format</strong> is ignored.</td>
</tr>
</tbody>
</table>

### Interactive plotting

If you want to take a closer look at something in particular, additional plotting methods are available by importing `plot.py` as a module in an interactive session. You have to use a custom class called `Trial`, which creates a "handle" or "view" onto a given set of samples, based on the trial label.

General outline for interactive use:

 - import the `plot` module
 - create an instance of the `Trial` class
 - use that instance to generate your plots

Here's a concrete example using Spyder's console:

```python
# Note: assumes you've already run `bin/sample.py --step 5`,
#       so that the data for `lemmata-30-5-0` already exists 
#       on your computer.

# import the plotting methods
from bin import plot

# load the data
trial = plot.Trial('lemmata-30-5-0')

# create a single-author graph
fig = trial.plotAuthor('vergil')

# save to a file
fig.savefig('vergil-closeup.pdf')
```

Besides `plotAuthor`, there are a couple of other methods provided by the `Trial` class. They all behave similarly—they must be called using a `Trial` object (you can reuse the same one as much as you want), and they return a figure (technically, an instance of `matplotlib.figure.Figure`). The figure is displayed automatically by Spyder, but you can also save it using the `savefig()` method as above. 

Here are the plotting methods available for a given trial:

* * *

#### plotAuthor(<var>auth</var> [options])

Produce a plot for a single author, by default labelling all samples by their first lines. This gets pretty crowded for trials where the <var>STEP</var> parameter is small. 

Arguments

<table>
<thead><tr><th>argument</th><th>description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><var>auth</var></td>
<td>The author to plot.</td>
</tr>
</tbody>
</table>

Options

<table>
<thead><tr><th>option</th><th>description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><var>marker</var></td>
<td>Symbol to mark each sample on the graph. Default is <samp>''</samp>, i.e., no symbols. Use <samp>marker='o'</samp> to show filled-circles, or see <a href="https://matplotlib.org/api/markers_api.html">here</a> for further options.</td>
</tr>
<tr>
<td valign="top"><var>points</var></td>
<td>Color for plotting symbols. Default is light grey, but you'll only see it if you set <var>marker</var>. You can use <a href="https://www.w3schools.com/colors/colors_hexadecimal.asp">HTML-style hex codes</a> (e.g. <samp>'#ff0000'</samp> is red, <samp>'#00ffff'</samp> is cyan, etc.), or see <a href="https://matplotlib.org/api/colors_api.html">here</a> for other options.</td>
</tr>
<tr>
<td valign="top"><var>text</var></td>
<td>Color for the text of sample labels, as above.</td>
</tr>
</tbody>
</table>

Example

```python
fig = trial.plotAuthor('silius_italicus')
```

* * *

#### plotTestPassages(<var>filename</var> [options])

This method is used to graph specific passages that you've already identified and labelled as belonging to particular categories, like type scenes. Requires a text file containing a list of passages to plot, in which each row represents one passage, with four whitespace-separated columns: 

<samp><var>AUTHOR</var>   <var>LOC_START</var>   <var>LOC_STOP</var>    <var>CATEGORY</var></samp>

The second and third columns give the first and last lines, respectively, in the format <samp><var>BOOK</var>.<var>LINE</var></samp>. The fourth column gives a scene category label, like <samp>banquet</samp> or <samp>battle</samp>. See the files in <a href="https://github.com/cwf2/mta_summer_2018/tree/master/conf/bench"><code>conf/bench/</code></a> for example data.

Arguments

<table>
<thead><tr><th>argument</th><th>description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><var>filename</var></td>
<td>Path to a text file with passages to plot.</td>
</tr>
</tbody>
</table>

Options

<table>
<thead><tr><th>option</th><th>description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><var>title</var></td>
<td>A title for the graph.</td>
</tr>
</tbody>
</table>

Example

```python
fig = trial.plotTestPassages('conf/bench/test_passages.txt')
```


* * *

#### tracePassage(<var>author</var>, <var>loc_start</var>, <var>loc_stop</var> [options])

This method produces a background showing all the samples in a given author in light grey, then overlays on top of this a small set of contiguous samples representing a specific passage. 

Having used `plotAuthor()` to get an overview for a work, you can then pick out individual regions of interest using `tracePassage()`.

Arguments

<table>
<thead><tr><th>argument</th><th>description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><var>author</var></td>
<td>The author in which the passage is located.</td>
</tr>
<tr>
<td valign="top"><var>loc_start</var></td>
<td>First line of the passage. Note: this must be a <strong>string</strong>, of the format <samp>'<var>BOOK</var>.<var>LINE</var>'.</td>
</tr>
<tr>
<td valign="top"><var>loc_stop</var></td>
<td>Last line of the passage. As above.</td>
</tr>
</tbody>
</table>

Options

<table>
<thead><tr><th>option</th><th>description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><var>anim</var></td>
<td>Set to <code>True</code> to produce an animated gif instead of a normal figure. Probably won't work unless you have ImageMagick installed.</td>
</tr>
</tbody>
</table>

Example

```python
fig = trial.tracePassage('vergil', '11.620', '11.650')
```
