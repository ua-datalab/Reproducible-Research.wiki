# Welcome to the Reproducible Research Wiki!

<img src="https://the-turing-way.netlify.app/_images/reproducibility.jpg" width=840>

(Image credit: [The Turing Way: a handbook to reproducible, ethical and collaborative data science](https://the-turing-way.netlify.app/index.html).)


## Reproducible Research

[Open science](https://en.wikipedia.org/wiki/Open_science)'s [reproducible research](https://en.wikipedia.org/wiki/Reproducibility) lets other researchers test an experiment, study, or statistical analysis's results. They can do this by using the same data, code, and analysis methods.

Reproducibility is when a science experiment can be done again with the same results. In [computational sciences](https://en.wikipedia.org/wiki/Computational_science), this means anyone can get the same results if they have all the data and code.

When research is reproducible, other scientists can do more studies on it. This can make the evidence stronger. It also helps when different studies on the same topic agree with each other.

In some fields like health and psychology, researchers are starting to share their study plans before they start. This lets others see how the research is done and helps avoid bad practices.

There are several ways to make reproducible research more common at research institutions. These include changing how research is assessed, offering training, building communities, providing resources, and checking the impact.

Many [publishing sources](https://www.nature.com/articles/533452a) have mentioned studies showing that a significant portion of scientific research cannot be repeated. This causes other scholars and the public to lose faith in scientific findings.

***

### Some benefits of reproducible research

* Increase the verifiability of your methods and results 
* Reduce possible data loss and save time for future projects
* Enable other researchers to build off of existing research
* Get credit for sharing and documenting your data
* Increase the visibility of your research

***

<img src="https://the-turing-way.netlify.app/_images/reproducible-definition-grid.svg" width=840>

<img src="https://the-turing-way.netlify.app/_images/reproducible-matrix.jpg" width=480>

(Image credit: [The Turing Way: handbook to reproducible, ethical and collaborative data science](https://the-turing-way.netlify.app/index.html).)

Here are the definitions of the different aspects of reproducible research outlined in the matrix:

* [**Reproducible:**](https://en.wikipedia.org/wiki/Reproducibility) If you perform the same steps on the same data and get the same result every time, it's reproducible.

* **Replicable:** If you perform the same analysis on different data and get similar results, it's replicable.

* **Robust:** If you use different analysis methods on the same data to answer the same question (such as using two different programming languages) and get similar or identical results, it's robust. This means the results aren't tied to the specific programming language used.

* **Generalizable:** If you can get replicable and robust findings, you can make generalized results. However, just running an analysis with different software or data doesn't make it generalized. More work is needed to see how well the results apply to all parts of the research question. Being able to generalize means the results aren't tied to a specific dataset or version of the analysis process.
***

<img src="https://foss.cyverse.org/assets/reproducibility-spectrum.png" width=840>

(Image credit: [R.D. Peng (2011), Reproducible Research in Computational Science](https://www.science.org/doi/10.1126/science.1213847). Science) 

***

### FAIR Principles

<img src="https://open-science-training-handbook.github.io/Open-Science-Training-Handbook_EN/Images/02%20Open%20Science%20Basics/02_open_research_data_material.png" width=840>

(Image credit: [Open Science Training Book](https://open-science-training-handbook.github.io/Open-Science-Training-Handbook_EN/)) 

These data principles are essential for reproducibility

* Data are **Findable** - create and use [metadata](https://en.wikipedia.org/wiki/Metadata) to support discovery. Upload the data to an online [research data repository](https://en.wikipedia.org/wiki/Research_data_archiving) and obtain a [Digital Object Identifier (DOI)](https://en.wikipedia.org/wiki/Digital_object_identifier) persistent identifier. 
* Data are **Accessible** - make sure that mechanisms to access the data are clear.
* Data are **Interoperable** - structure data with common formats and standards so that data can be integrated with other data, applications, and workflows.
* Data are **Reusable** - apply appropriate licenses that enable reuse.

### Data Publishing

Data publishing, like Open Access for research articles and books, is gaining attention as funders expect research data to be findable, accessible, and open.

Multiple ways to make research data accessible include publishing as supplemental material, hosting on websites or repositories like [Dataverse](https://dataverse.org/), [Dryad](https://datadryad.org/stash), [figshare](https://figshare.com/), [Zenodo](https://zenodo.org/), and data papers in journals like Springer Nature's [Scientific Data](https://www.nature.com/sdata/) and CODATA's [Data Science Journal](https://codata.org/publications/data-science-journal/).

The University of Arizona [Research Data Repository (ReDATA)](https://arizona.figshare.com/) is the institution's official repository for publicly archiving and sharing research materials (e.g., data, code, images, videos, etc.) created by the University of Arizona researchers.

### Tools for reproducibility

* Version control and file management tools like [Git](https://en.wikipedia.org/wiki/Git), [GitHub](https://en.wikipedia.org/wiki/GitHub), and [GitLab](https://en.wikipedia.org/wiki/GitLab) help in organizing files, providing reference points, and facilitating collaboration. Platforms like [Open Science Framework](https://en.wikipedia.org/wiki/Center_for_Open_Science) support sharing work efficiently.
* Utilizing [electronic lab notebooks](https://en.wikipedia.org/wiki/Electronic_lab_notebook) ensures digital backups of materials, especially in emergencies, while coding in [R](https://en.wikipedia.org/wiki/R_(programming_language)) and [Python](https://en.wikipedia.org/wiki/Python_(programming_language)) with [open licenses](https://en.wikipedia.org/wiki/Software_license) aids in code reproducibility and accessibility.
* Tools like software packages build automation[GNU Make](https://en.wikipedia.org/wiki/Make_(software)), document converter[Pandoc](https://en.wikipedia.org/wiki/Pandoc), and [Zip file formats](https://en.wikipedia.org/wiki/ZIP_(file_format)) assist in compiling, packaging, and reproducing research by controlling file generation, converting formats, and creating self-contained bundles for easy replication on different machines.
* Reproducible document creation software that allows integration of code sections, scientific notations, and environments. Examples of these are: 
   * the document preparation system [LaTEX](https://en.wikipedia.org/wiki/LaTeX) like [Overleaf](https://en.wikipedia.org/wiki/Overleaf); 
   * [R Markdown](https://rmarkdown.rstudio.com/lesson-1.html) used in RStudio; 
   * [Markdown](https://www.markdownguide.org/) used in Github; 
   * [Jupyter Notebooks](https://jupyter.org/) IDE for Python, R, and Julia;  
   * [Sphinx RST](https://sphinx-tutorial.readthedocs.io/step-1/) used in [ReadtheDocs](https://about.readthedocs.com/?ref=readthedocs.com)
and others. 


***

## Building a Data Science Project

<img src="https://carpentries-incubator.github.io/managing-computational-projects/fig/research-cycle.jpg" width=840>

A research project starts with a research idea. Then, we communicate with other researchers in our team. Then come the following steps:

* planning and designing the research work
* describing the research protocols
* deciding how data will be collected
* selecting methods and practices for processing and wrangling data
* conducting our studies and analysis
* publishing all the research objects so everybody can access it
* archiving it to ensure that our research is reusable, meaning, that someone else can go through this whole process of reproducing or building upon our work.

You can find different sources of directory structure for starting and organizing a data science project. One of the most popular data organization structures is available from the [Cookiecutter Data Science](https://drivendata.github.io/cookiecutter-data-science/) repo, represented by the following simplified diagram.

```
.
├── data            
│   ├── final                       # data after training the model
│   ├── processed                   # data after processing
│   ├── raw                         # raw data
├── docs                            # documentation for your project
├── .flake8                         # configuration for flake8 - a Python formatter tool
├── .gitignore                      # ignore files that cannot commit to Git
├── Makefile                        # store useful commands to set up the environment
├── models                          # store models
├── notebooks                       # store notebooks
├── .pre-commit-config.yaml         # configurations for pre-commit
├── pyproject.toml                  # dependencies for poetry
├── README.md                       # describe your project
├── src                             # store source code
│   ├── __init__.py                 # make src a Python module
│   ├── config.py                   # store configs 
│   ├── process.py                  # process data before training model
│   ├── run_notebook.py             # run notebook
│   └── train_model.py              # train model
└── tests                           # store tests
    ├── __init__.py                 # make tests a Python module 
    ├── test_process.py             # test functions for process.py
    └── test_train_model.py         # test functions for train_model.py
```

(If desired, when creating a new project you can clone/import this repository: 
https://github.com/clizarraga-UAD7/data-science-template)


***

## References

### Available Carpentries Lessons on Reproducibility

There are two lessons focused on Reproducibility using R in the Carpentries. 

- [R for Reproducible Scientific Analysis](https://swcarpentry.github.io/r-novice-gapminder/). Software Carpentry. 
- [Reproducible Research Introduction](https://datacarpentry.org/rr-intro/). Data Carpentry. 
- [Managing Open and Reproducible Computational Projects](https://carpentries-incubator.github.io/managing-computational-projects/index.html). Carpentries Incubator.

### General 

- [Open Science Training Handbook](https://open-science-training-handbook.github.io/Open-Science-Training-Handbook_EN/). [FOSTER Open Science](https://www.fosteropenscience.eu/).
- [Reproducibility and Replicability in Science](https://nap.nationalacademies.org/catalog/25303/reproducibility-and-replicability-in-science). National Academies Press. 
- [The Turing Way handbook to reproducible, ethical and collaborative data science.](https://the-turing-way.netlify.app/index.html)
- [Open Science and Reproducible Research Learning Resources](https://github.com/ua-data7/LearningResources/wiki/Open-Science-&-Reproducible-Research)

***

Created: 2024-05-11 (C. Lizárraga); Updated: 2024-05-20 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
