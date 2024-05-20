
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

### All files should be human-readable

### Explicitly tie your files together

### Have a plan to organize, store, and make your files available. 









## References

- [Making your Research Reproducible](https://hbctraining.github.io/reproducibility-tools/lessons/01-Rmarkdown_basics.html)
- [R for Data Science (2e)](https://r4ds.hadley.nz/). Wickham, H., Çetinkaya-Rundel, M., & Grolemund, G. (2023).
- [R for Reproducible Scientific Analysis](https://swcarpentry.github.io/r-novice-gapminder/index.html). Software Carpentry. 
- [Reproducible Research Introduction](https://datacarpentry.org/rr-intro/). Data Carpentry. 


***

Created: 2024-05-11 (C. Lizarraga); Updated: 2024-05-20 (C. Lizarraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona, 2024.

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
