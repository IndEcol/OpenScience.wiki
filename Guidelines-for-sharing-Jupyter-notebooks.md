[Jupyter notebooks](http://jupyter.org/) are a way of sharing code with inline documentation. These are guidelines for how to share Jupyter notebooks as supporting information for papers.

# Share both human-readable and executable versions

A Jupyter notebook is a JSON format which is not human-readable without having Python and Jupyter installed. So two versions of the notebook should be made available:

1. The original, executable notebook (`.ipynb` file)
2. A human readable version of the notebook (PDF or HTML)

The human readable version could be exported from Jupyter and saved as a static file. Services such as [nbviewer](http://nbviewer.jupyter.org/) can also be used.

> Example in a published article: link to notebook on nbviewer in footnote #2: [article](https://onlinelibrary.wiley.com/doi/full/10.1111/jiec.12698) | [on nbviewer](http://nbviewer.jupyter.org/github/ricklupton/bayesian-mfa-paper/blob/master/2%20-%20View%20results.ipynb)

# Archiving code

- [Zenodo](https://zenodo.org/) can archive code from GitHub automatically and give you a DOI. Backed by CERN.

# Run Jupyter notebooks online without needing to install

[myBinder](https://mybinder.org/) lets you run Jupyter notebooks stored in a GitHub repository online in the browser without having to install anything.

> Example: [floWeaver](https://github.com/ricklupton/floweaver) has a link to the [quickstart tutorial](https://mybinder.org/v2/gh/ricklupton/floweaver/master?filepath=docs%2Ftutorials%2Fquickstart.ipynb) on the front page, letting you quickly have a go and try the project.
>
> This isn't directly from a paper but you could do the same thing there by including a link in the paper.