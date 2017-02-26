# Tips and Tricks for Jupyter Notebooks


## LaTeX
In a Markdown cell, use LaTeX math commands with $$__$$, it will be rendered as a formula using MathJax.

## Keyboard Shortcuts

Jupyter has a list of keyboard shortcuts that can be accessed by typing `Cmd + Shift + P` or going to `Help > Keyboard Shortcuts`. This will make coding go by much faster...

* `Esc` takes you into command mode, where you can navigate the notebook using arrow keys
* In command mode: `A` inserts a new cell above, and `B` a cell below
* In command mode: `M` changes the cell to Markdown, `Y` back to code
* `Enter` will take you from command back into edit mode for a cell

## IPython Magic Commands

* `%lsmagic` lists all magic commands
* `%matplotlib inline` provides interactivity with plots, but can be a little slow
* `%%time` gives you information about a single run of the code in your cell -- computing time
* `%%timet` uses the Python timeit module, which runs a statement 100,000 times and provides the mean of the fastest three times.
* `%writefile%` saves the content of that cell to an external file, e.g. **%%writefile pythoncode.py** followed by code in a cell.
* `%%pycat` popup window of code file **pythoncode.py**
* `%prun` prints how much time each function was called within a statement, time of each call, and the total time of all runs of the function.
* `%pdb` place this function at the beginning of a function cell to debug



## A few good references include:

*  [Jupyter Notebook tips, tricks, and shortcuts](https://www.dataquest.io/blog/jupyter-notebook-tips-tricks-shortcuts/)
