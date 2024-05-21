
<img src="https://hbctraining.github.io/reproducibility-tools/img/rmarkdown_workflow.png" width=480>

## Practical tips for Reproducible Research

### Document everything.

The first thing to do is to record your R session info. The R command `sessionInfo()`,  prints a record of the computational environment and all packages installed.

```
# Print R session info
sessionInfo()
```


**How to List Installed Packages with Versions in R**

You can use the following script to print all installed packages and their versions.

```
packINFO <- as.data.frame(installed.packages())[,c("Package", "Version")]
rownames(packINFO) <- NULL
# See the first installed packages 
head(packINFO)
```

To find the version of a specific package
```
packINFO[packINFO$Package == "package_name", ]
```

To check if a package is installed
```
system.file(package="package_name")
``` 

**What functions and datasets are in a package?**

You can use the command `help(package="package_name")`.


### Everything is a text file

The simplest file format is a text file. 

* Data can be stored in a comma-separated-values ([.csv](https://en.wikipedia.org/wiki/Comma-separated_values)) file. 
* The code is saved as text in [.R files](https://en.wikipedia.org/wiki/R_(programming_language)#Examples).
* Documents are stored as text in LaTEX ([.tex](https://en.wikipedia.org/wiki/LaTeX))  or Markdown ([.md](https://en.wikipedia.org/wiki/Markdown)) files.

All these text file formats are transportable and compatible with all past, present, and future operating systems. 

### All files should be human-readable

When writing machine-readable code, a best practice is to include comments. These offer context and explanations about what the code is doing, as well as describe the meanings of variables and the purposes of functions or sections, for current and future readers.

```
# This is a code comment
# To compute the average, compute the sum of all values and divide it by n, the number of values
sum = 4 + 2 + 7
n = 3
average = sum / n 

```

Commenting code best practices:
* write a comment before a block of code describing what the code does
* comment any line that is ambiguous

Also, it is a good practice to include a header in each file. The header at least should include:
* a description of what the file does
* the date when it was updated
* the name of the file's creator and any contributors
 
### Explicitly tie your files together

Since all sources of code are text files, you must include instructions like file dependencies,  required input files, resulting output files,  and computing environment requirements.

### Have a plan to organize, store, and make your files available. 

Lastly, facilitate independent researchers in replicating your work. Organize your files so that others can easily understand how to use your code and reproduce your results.

## R Markdown

R Markdown is a free, open-source package that amalgamates code, text, and data visualizations into one document. It's a variant of Markdown, a markup language enabling users to create plain text files with formatted text, images, headers, and links. R Markdown documents are composed in markdown and carry the extension .Rmd.

This is an R Markdown file, a plain text file that has the extension `.Rmd`:

````
---
title: "Diamond sizes"
date: 2016-08-25
output: html_document
---

```{r setup, include = FALSE}
library(ggplot2)
library(dplyr)

smaller <- diamonds %>% 
  filter(carat <= 2.5)
```

We have data about `r nrow(diamonds)` diamonds. Only 
`r nrow(diamonds) - nrow(smaller)` are larger than
2.5 carats. The distribution of the remainder is shown
below:

```{r, echo = FALSE}
smaller %>% 
  ggplot(aes(carat)) + 
  geom_freqpoly(binwidth = 0.01)
```
````

To create an R Markdown report, follow these steps:

- Open a plain text file
- Save the file with the .Rmd extension
- Open the file in RStudio IDE
- Click the icon to execute each code chunk

Here are some tips when using R Markdown:

- Insert a blank line between each line of code to separate them in the output
- Ensure at least one blank line between adjacent format elements that differ, such as section headers and body text
- Use options such as eval = FALSE, include = FALSE, echo = FALSE, message = FALSE, or warning = FALSE to control whether a code block is executed and what results are incorporated in the final report

## Quarto

[Quarto](https://quarto.org/) is an open-source publishing system for creating documents that combine code, prose, and results. It's designed for students, researchers, data analysts, and scientists. Quarto documents are based on Markdown, so they're easy to use for those who are familiar with Markdown.

This is a Quarto file – a plain text file that has the extension `.qmd`:

````
```
---
title: "Diamond sizes"
date: 2022-09-12
format: html
---

```{r}
#| label: setup
#| include: false

library(tidyverse)

smaller <- diamonds |> 
  filter(carat <= 2.5)
```

We have data about `r nrow(diamonds)` diamonds.
Only `r nrow(diamonds) - nrow(smaller)` are larger than 2.5 carats.
The distribution of the remainder is shown below:

```{r}
#| label: plot-smaller-diamonds
#| echo: false

smaller |> 
  ggplot(aes(x = carat)) + 
  geom_freqpoly(binwidth = 0.01)
```
````

Quarto documents can be used for: Communicating, Capturing R code, and Long-term code capture. 

Quarto can be used with RStudio/Posit to:
* Edit code and Markdown
* Preview the rendered document in the Viewer tab
* Render the file with a keyboard shortcut or single-click
* Automatically render when you save
* Use the visual editor for WYSIWYM authoring 

## Quarto or R Markdown?

R Markdown documents are also compatible with Python, along with bash, Julia, C, and SQL. However, unlike R Markdown, which uses R and `knitr` to render your document, Quarto does not require R. Quarto utilizes separate pluggable language "engines" for computations, making cross-language functionality easier to support.

Despite its compatibility, R Markdown is primarily designed for R users. In contrast, Quarto does not prioritize R. Developed by the same core team as R Markdown, Quarto will receive equivalent support and extensions.

## References

- [Making your Research Reproducible](https://hbctraining.github.io/reproducibility-tools/lessons/01-Rmarkdown_basics.html)
- [R for Data Science (2e)](https://r4ds.hadley.nz/). Wickham, H., Çetinkaya-Rundel, M., & Grolemund, G. (2023).
- [R for Reproducible Scientific Analysis](https://swcarpentry.github.io/r-novice-gapminder/index.html). Software Carpentry. 
- [Reproducible Research Introduction](https://datacarpentry.org/rr-intro/). Data Carpentry. 
- [R Markdown](https://r4ds.had.co.nz/r-markdown.html). Hadley Wickham. 
- [Quarto](https://r4ds.hadley.nz/quarto). Hadley Wickham. 
- [Quarto.org](https://quarto.org/)
- [R for Data Science (1ed)](https://r4ds.had.co.nz/index.html). Hadley Wickham, Garrett Grolemund.
- [R for Data Science (2ed)](https://r4ds.hadley.nz/). Hadley Wickham, Mine Cetinkaya-Rundel, Garrett Grolemund.



***

Created: 2024-05-11 (C. Lizarraga); Updated: 2024-05-20 (C. Lizarraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
