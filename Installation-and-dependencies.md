
# Simple install

Note: The simple install assumes you already have the required dependencies or will install them as needed. [Please review that all dependencies meet the correct version numbers.](https://github.com/agmcfarland/GeneGrouper/wiki/Installation-and-dependencies#requirements-and-dependencies)

```
pip install GeneGrouper
```


# Creating a conda environment with all dependencies and GeneGrouper

**This is the recommended way to install and run GeneGrouper.**

These instructions will install all dependencies and GeneGrouper in a single [conda environment](https://conda.io/projects/conda/en/latest/user-guide/install/index.html#regular-installation). 


**Installing Python and bioinformatic dependencies**

```
conda create -n GeneGrouper_env python=3.9

source activate GeneGrouper_env

conda config --add channels defaults

conda config --add channels bioconda

conda config --add channels conda-forge

pip install biopython scipy scikit-learn pandas matplotlib GeneGrouper

conda install -c bioconda mcl blast mmseqs2 fasttree mafft
```

**Installing R packages**

If you do not have R in your path (i.e. the command ```which R ``` does not print a /path/to/R), you can install R using conda:

```
conda install -c conda-forge r-base=4.1.1 r-essentials
```

If you already have R installed, or after installing R, install the following packages from the CRAN and Bioconductor repositories:
(This might take a ~6 minutes if you have a fresh installation of R. If you already have R set up, it will depend on how many of these packages you already have installed.)

```
conda install -c conda-forge r-svglite r-reshape r-ggplot2 r-cowplot r-dplyr r-gggenes r-ape r-phytools r-BiocManager
```

```
# enter R environment
R

# install additional packages
install.packages('groupdata2',repos='https://cloud.r-project.org/', quiet=TRUE)

BiocManager::install("ggtree")

# quit
q(save="no")
```


# After installation

[Try out GeneGrouper by following along an example workflow with some provided data!](https://github.com/agmcfarland/GeneGrouper/wiki/GeneGrouper-tutorial-with-data)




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

