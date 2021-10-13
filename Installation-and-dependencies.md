
# Simple install

Note: The simple install assumes you already have the required dependencies or will install them as needed. [Please review that all dependencies meet the correct version numbers.](https://github.com/agmcfarland/GeneGrouper/wiki/Installation-and-dependencies#requirements-and-dependencies)

```
pip install GeneGrouper
```


# Creating a conda environment with all dependencies and GeneGrouper

These instructions will install all dependencies and GeneGrouper in a single [conda environment](https://conda.io/projects/conda/en/latest/user-guide/install/index.html#regular-installation). 

**This is the recommended way to install and run GeneGrouper.**

```
conda create -n GeneGrouper_env python=3.9

source activate GeneGrouper_env

conda config --add channels defaults

conda config --add channels bioconda

conda config --add channels conda-forge

pip install biopython scipy scikit-learn pandas matplotlib GeneGrouper

conda install -c bioconda mcl blast mmseqs2 fasttree mafft
```


If you do not have R in your path (i.e. the command ```which R ``` does not print a /path/to/R), you can install R using conda:

```
conda install r-base=4.1.1

conda install -c conda-forge r-essentials
```

If you already have R installed, or after installing R, install the following packages from the CRAN and Bioconductor repositories:
(This might take about 10 minutes if you have a fresh installation of R and ran the previous code segment. If you already have R set up, it will only take a minute.)


```
# enter R environment
R

# download required packages from CRAN. Make sure to specify download location.
packages <- c("reshape", "ggplot2", "cowplot", "dplyr", "gggenes", "groupdata2", "svglite", "ape", "phytools", "BiocManager")

install.packages(setdiff(packages, rownames(installed.packages()))) 
```

```
# download bioconductor packages
BiocManager::install("ggtree")

# quit
q()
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

