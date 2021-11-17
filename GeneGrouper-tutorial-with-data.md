In this section we use GeneGrouper to search for two different genes and the gene clusters they represent.

If you need help installing GeneGrouper or its dependencies, please see the [installation help page](https://github.com/agmcfarland/GeneGrouper/wiki/Installation-and-dependencies)


# Download data 

**Create the `gg_tutorial` directory and `cd` into it.**

```
mkdir gg_tutorial
cd ./gg_tutorial
```

Afterwards, download the data using either **option 1** or **option 2**:

**Option 1: Download data with `svn`**

```
svn checkout https://github.com/agmcfarland/GeneGrouper/trunk/test_data/genomes
svn checkout https://github.com/agmcfarland/GeneGrouper/trunk/test_data/query_genes
```

**Option 2: Download data with [DownGit](https://downgit.github.io/#/home) by clicking the two links below**

[Download genomes](https://downgit.github.io/#/home?url=https://github.com/agmcfarland/GeneGrouper/tree/main/test_data/genomes)

[Download query genes](https://downgit.github.io/#/home?url=https://github.com/agmcfarland/GeneGrouper/tree/main/test_data/query_genes)

Make sure to drag and drop the two folders into gg_tutorial and unzip them.


Afterwards, make sure that the following directory structure is present:

```
├── gg_tutorial
│   ├── genomes
│   ├── query_genes
```


**After the data has been downloaded using either method, `gunzip` all genomes in ./genomes folder**

```
gunzip ./genomes/*.gz
```

There will be 15 genomes total composed of four *Salmonella enterica*, three *Klebsiella pneumoniae*, four *Citrobacter* spp., and four *Pseudomonas aeruginosa* genomes.

All done! Now we can build a database of the genomes using GeneGrouper


# Build the GeneGrouper database

```
GeneGrouper \
-g genomes -d example_search \
build_database
```

You should have now have the following directory structure:

```
├── gg_tutorial
│   ├── genomes
│   ├── query_genes
│   ├── example_search
│   │   ├── assemblies
│   │   ├── blast_database
│   │   ├── genomes.db
```
# Search for the MexAB-OprM gene cluster

**We will search for the MexAB-OprM gene cluster in all of our genomes**

The MexAB-OprM gene cluster codes for the MexAB-OprM efflux pump.

It is expected that only *Pseudomonas aeruginosa* genomes carry MexAB-OprM. All genomes also carry an average of ten similar efflux pumps that we must differentiate from.

Our search will use **mexB** as the query gene and find all genes that have at minimum 20% identity and 80% coverage. Genes that meet this criteria are called *seed genes*. All genes 5,000 basepairs upstream and downstream of the seed gene will be extracted and used for grouping. 

```
GeneGrouper \
-n mexb -d example_search -g genomes \
find_regions \
-f query_genes/mexb.txt \
-us 5000 \
-ds 5000 \
-i 20 \
-c 80
```

You should now have the following directory structure:

```
├── gg_tutorial
│   ├── genomes
│   ├── query_genes
│   ├── example_search
│   │   ├── assemblies
│   │   ├── blast_database
│   │   ├── genomes.db
│   │   ├── pdua
│   │   │   ├── internal_data
│   │   │   ├── visualizations
│   │   │   ├── group_region_seqs.faa
│   │   │   ├── seed_results.db
│   │   │   ├── group_regions.csv
│   │   │   ├── group_statistics_summmary.csv
│   │   │   ├── group_taxa_summary.csv
│   │   │   ├── representative_group_member_summary.csv
```

We will now visualize the groups that have been built

```
GeneGrouper \
-n ./mexb -d ./example_search \
visualize \
--visual_type main
```
<img src="https://github.com/agmcfarland/GeneGrouper/blob/main/docs/group_summary_1.png" alt="group_summary_1" width=1000>








