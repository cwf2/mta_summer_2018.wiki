Here's the revised workflow that I've been using.

### Generate a set of PCA features, give the trial a name. 

Run `sample.py` with the following parameters:

<table>
<col width="160"><col width="*">
<thead><tr><th>option</th><th>description</th></tr></thead>
<tbody>
<tr>
<td><strong>--size</strong> <var>SIZE</var></td>
<td>Create samples of <var>SIZE</var> lines each. Default is <samp>30</samp>.</td>
</tr>
<tr>
<td><strong>--offset</strong> <var>OFFSET</var></td>
<td>Skip <var>OFFSET</var> lines before the first sample. Default is <samp>0</samp>.</td>
</tr>
<tr>
<td><strong>--step</strong> <var>STEP</var></td>
<td>Move the sample window <var>STEP</var> lines each time. Default is <var>SIZE</var>, i.e., no overlap between samples.</td>
</tr>
<tr>
<td><strong>--feature</strong> <var>FEATURE</var></td>
<td>The feature to sample. Default is <samp>lemmata</samp>, and shouldn't need to be changed.</td>
</tr>
<tr>
<td><strong>--label</strong>  <var>LABEL</var></td>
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
<td><strong>--title</strong> <var>TITLE</var></td>
<td>Title for the resulting graph. Default is <var>TRIAL</var>.</td>
</tr>
<tr>
<td><strong>--out</strong> <var>FILE</var></td>
<td>Filename for the output image. Default is <samp>plot/<var>TRIAL</var>.pdf</samp></td>
</tr>
<tr>
<td><strong>--format<strong> <var>FMT</var></td>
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

#### plotAuthor(<var>auth</var>)

Arguments

<table>
<col width="160"><col width="*">
<thead><tr><th>argument</th><th>description</th></tr></thead>
<tbody>
<tr>
<td><var>auth</var></td>
<td>The author to plot.</td>
</tr>
</tbody>
</table>

Options

<table>
<col width="160"><col width="*">
<thead><tr><th>option</th><th>description</th></tr></thead>
<tbody>
<tr>
<td><var>marker</var></td>
<td>Symbol to mark each sample on the graph. Default is <samp>''</samp>, i.e., no symbols. Use <samp>marker='o'</samp> to show filled-circles, or see <a href="https://matplotlib.org/api/markers_api.html">here</a> for further options.</td>
</tr>
<tr>
<td><var>points</var></td>
<td>Color for plotting symbols. Default is light grey, but you'll only see it if you set <var>marker</var>. You can use <a href="https://www.w3schools.com/colors/colors_hexadecimal.asp">HTML-style hex codes</a> (e.g. <samp>'#ff0000'</samp> is red, <samp>'#00ffff'</samp> is cyan, etc.), or see <a href="https://matplotlib.org/api/colors_api.html">here</a> for other options.</td>
</tr>
<tr>
<td><var>text</var></td>
<td>Color for the text of sample labels, as above.</td>
</tr>
</tbody>
</table>
