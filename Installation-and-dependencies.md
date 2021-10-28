
# Simple install

Note: The simple install assumes you already have the required dependencies or will install them as needed. [Please review that all dependencies meet the correct version numbers.](https://github.com/agmcfarland/GeneGrouper/wiki/Installation-and-dependencies#requirements-and-dependencies)

```
pip install GeneGrouper
```


# Creating a conda environment with all dependencies and GeneGrouper

**This is the recommended way to install and run GeneGrouper.**

These instructions will install all dependencies and GeneGrouper in a single [conda environment](https://conda.io/projects/conda/en/latest/user-guide/install/index.html#regular-installation). 

[Why use a conda environment?](https://conda.io/projects/conda/en/latest/user-guide/concepts/environments.html#:~:text=A%20conda%20environment%20is%20a,NumPy%201.6%20for%20legacy%20testing.)


**Installing Python and bioinformatic dependencies for grouping**

```
conda create -n GeneGrouper_env python=3.9

source activate GeneGrouper_env #or try: conda activate GeneGrouper_env

conda config --add channels defaults

conda config --add channels bioconda

conda config --add channels conda-forge

pip install biopython scipy scikit-learn pandas matplotlib GeneGrouper

conda install -c bioconda mcl blast mmseqs2 fasttree mafft
```

**Installing R and required packages for visualizations**

```
conda install -c conda-forge r-base=4.1.1 r-svglite r-reshape r-ggplot2 r-cowplot r-dplyr r-gggenes r-ape r-phytools r-BiocManager r-codetools

# enter R environment
R

# install additional packages from CRAN
install.packages('groupdata2',repos='https://cloud.r-project.org/', quiet=TRUE)

# install additional packages from 
BiocManager::install("ggtree")

# quit
q(save="no")
```

# Installing R packages separately

If you'd prefer to use your own R installation make sure to install the following packages. And make sure your R version is 4.0 or greater!

```
packages <- c("reshape", "ggplot2", "cowplot", "dplyr", "gggenes", "groupdata2", "svglite", "BiocManager", "ape", "phytools")

install.packages(setdiff(packages, rownames(installed.packages())),repos='https://cloud.r-project.org/', quiet=TRUE) 

BiocManager::install("ggtree")
```

# After installation

[Try out GeneGrouper by following along an example workflow with some provided data!](https://github.com/agmcfarland/GeneGrouper/wiki/GeneGrouper-tutorial-with-data)

[Download genomes to get started](https://github.com/agmcfarland/GeneGrouper/wiki/Frequently-Asked-Questions#1-where-can-i-download-genbank-format-refseq-genomes-with-file-extension-gbff)

[Check out basic usage workflows](https://github.com/agmcfarland/GeneGrouper#basic-usage)


# Requirements and dependencies

**Note:** Make sure package versions meet or exceed the versions listed below:


**[Python>=3.6](https://www.python.org/)**

[biopython=1.79](https://biopython.org/wiki/Packages)

[scipy=1.7.1](https://www.scipy.org/install.html#distributions)

[scikit-learn=1.0](https://scikit-learn.org/stable/)

[pandas=1.3.3](https://pandas.pydata.org/docs/index.html)

[matplotlib=3.4.3](https://matplotlib.org/)

[mmseqs2=13.45111]( https://github.com/soedinglab/MMseqs2)

[mcl=14.137](https://github.com/JohannesBuchner/mcl)

[blast=2.10.1]( https://anaconda.org/bioconda/blast)

[fasttree=2.1.10]( https://anaconda.org/bioconda/fasttree)

[mafft=7.487]( https://anaconda.org/bioconda/mafft)

**[R>=4.0.0 (for visualizations)](https://www.r-project.org/)**

[gggenes=‘0.4.0’](https://cran.r-project.org/web/packages/gggenes/vignettes/introduction-to-gggenes.html)

[reshape=‘0.8.8’](https://cran.r-project.org/web/packages/reshape/index.html)

[ggplot2=‘3.3.5’](https://cran.r-project.org/web/packages/ggplot2/index.html)

[cowplot=‘1.0.0’](https://cran.r-project.org/web/packages/cowplot/vignettes/introduction.html)

[dplyr=‘1.0.0’](https://cran.r-project.org/web/packages/dplyr/vignettes/dplyr.html)

[groupdata2](https://cran.r-project.org/web/packages/groupdata2/vignettes/introduction_to_groupdata2.html)

[ggtree=‘2.2.1’](https://bioconductor.org/packages/release/bioc/html/ggtree.html)

[ape=‘5.4’](https://cran.r-project.org/web/packages/ape/index.html)

[phytools=‘0.7.47’](https://cran.r-project.org/web/packages/phytools/index.html)

[bioconductor>="3.11"](https://www.bioconductor.org/)

