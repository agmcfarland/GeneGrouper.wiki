
# Simple install

Note: The simple install assumes you already have the required dependencies, or will install them as needed.

```pip install GeneGrouper```


# Creating a conda environment with all dependencies

Creating a self-contained conda environment for GeneGrouper with all required dependencies.

```
conda create -n GeneGrouper_env python=3.9
source activate GeneGrouper_env
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
pip install biopython scipy scikit-learn pandas matplotlib
conda install -c bioconda mcl blast mmseqs2 fasttree mafft
```


If you do not have R in your path (i.e. the command ```which R ``` does not print a /path/to/R), you can install R using conda:

```
conda install r-base=4.1.1
```

If you already have R installed, or after installing R, install the following packages from the CRAN repository:
(This might take a while if you have a fresh installation of R!)

Make sure to select the CRAN mirror closest to your physical location.

```
# enter R environment
R
# download required packages from CRAN. make sure to specify download location.
packages <- c("reshape", "ggplot2", "cowplot", "dplyr", "gggenes", "groupdata2", "svglite","ape", "phytools", "BiocManager")
install.packages(setdiff(packages, rownames(installed.packages()))) 
# download bioconductor packages
BiocManager::install("ggtree")
# quit
q()
```

Afterwards,

```
pip install GeneGrouper
```

# Requirements and dependencies

[Python >= 3.6](https://www.python.org/)

[biopython](https://biopython.org/wiki/Packages)

[scikit-learn](https://scikit-learn.org/stable/)

[pandas](https://pandas.pydata.org/docs/index.html)

[matplotlib](https://matplotlib.org/)

[MMseqs2]( https://github.com/soedinglab/MMseqs2)

[MCL](https://github.com/JohannesBuchner/mcl)

[BLAST]( https://anaconda.org/bioconda/blast)

[R >= 4.0.0 (for visualizations)](https://www.r-project.org/)

[gggenes](https://cran.r-project.org/web/packages/gggenes/vignettes/introduction-to-gggenes.html)

[reshape](https://cran.r-project.org/web/packages/reshape/index.html)

[ggplot2](https://cran.r-project.org/web/packages/ggplot2/index.html)

[cowplot](https://cran.r-project.org/web/packages/cowplot/vignettes/introduction.html)

[dplyr](https://cran.r-project.org/web/packages/dplyr/vignettes/dplyr.html)

[groupdata2](https://cran.r-project.org/web/packages/groupdata2/vignettes/introduction_to_groupdata2.html)

[ggtree](https://bioconductor.org/packages/release/bioc/html/ggtree.html)

[ape](https://cran.r-project.org/web/packages/ape/index.html)

[phytools](https://cran.r-project.org/web/packages/phytools/index.html)

# R package versions

> packageVersion("reshape")
[1] ‘0.8.8’

> packageVersion("reshape")
[1] ‘0.8.8’

> packageVersion("ggplot2")
[1] ‘3.3.5’

> packageVersion("cowplot")
[1] ‘1.0.0’

> packageVersion("dplyr")
[1] ‘1.0.0’

> packageVersion("gggenes")
[1] ‘0.4.0’

> packageVersion("groupdata2")
[1] ‘1.4.1’

> packageVersion("ggtree")
[1] ‘2.2.1’

> packageVersion("ape")
[1] ‘5.4’

> packageVersion("phytools")
[1] ‘0.7.47’
