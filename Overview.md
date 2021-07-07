
# Why use GeneGrouper?

GeneGrouper is used to understand what kinds of gene clusters are present in a set of genomes and how conserved their gene content is.

GeneGrouper searches a set of user-inputted genomes for a user-inputted query gene using BLAST. When GeneGrouper finds a hit, it extracts the upstream and downstream genes surrounding that seed gene **(Fig. 1 A-C)**. The extracted regions are then separated into groups of regions that have similar gene content using DBSCAN **(Fig. 1 D)**. 

GeneGrouper's tabular and visual outputs show the user how many groups of unique regions were found and their architectures **(Fig. 1D middle)** , how many regions are in each group **(Fig 1.D group member counts)** , and how conserved the gene content is in each group **(Fig 1.D dissimilarity)**. Additional data provided by GeneGrouper shows which genomes carry which regions/groups, the gene content within the each region, and how similar the gene content in a region is relative to other regions in that group.

[[https://github.com/agmcfarland/GeneGrouper/tree/main/docs/overview_figure.png|alt=octocat]]

![woo](https://github.com/agmcfarland/GeneGrouper/blob/master/docs/overview_figure.png)

![](https://github.com/agmcfarland/GeneGrouper/blob/master/docs/overview_figure.png)

![](https://github.com/agmcfarland/GeneGrouper/tree/main/docs/overview_figure.png)

[wowow](https://github.com/agmcfarland/GeneGrouper/blob/main/docs/overview_figure.png)


<img src="https://github.com/agmcfarland/GeneGrouper/blob/main/docs/overview_figure.png" alt="GeneGrouper overview figure" width=1000>

**Figure 1:** GeneGrouper overview (A-C). Panel D shows GeneGrouper results after searching 1,130 *Salmonella enterica* genomes for regions containing *pduA* homologs. Left panel shows BLAST statistics for each seed gene for each region. Middle panel shows the unique groups identified and their architecture. Right panel shows gene content conservation of each region and the number of regions binned to each group.


# Example application

**Introduction**

We wanted to know whether the catabolic Pdu gene cluster was present in 1,130 *Salmonella enterica* genomes. This gene cluster is made up of 23 genes **(Fig. 2)**. We expected one copy of the intact Pdu gene cluster per genome.

<img src="docs/pdu_gene_cluster.png" alt="Pdu gene cluster figure" width=1000>

**Figure 2.** Pdu gene cluster architecture. *pduA* is highlighted in red.
<br></br>

#### Methods

We used GeneGrouper  to search for all occurrences of the *pduA* gene, which is an important component of the Pdu gene cluster. We specified that if *pduA* is found, extract all genes 2,000 bp upstream and 18,000 bp downstream of it **(Fig. 2)**. This should encompass all 23 Pdu gene cluster genes. 

#### Results

GeneGrouper found 2,252 *pduA* hits and extracted the regiong surrounding each *pduA*. All 2,252 regions were binned into five different groups according to their gene content. Visual inspection of the output showed (Fig. 1 D center) that group 0 is composed of 1,120 regions that have the genes we expected to find in the Pdu gene cluster. The dissimilarity of the gene content for each member of each group was quantified. (Fig. 1 D right). Additionally, the identity and coverage of each *pduA* seed gene from each member compared to the query *pduA* gene was also quantified **(Fig. 1 D left)**. 

Other groups with different gene architectures from the Pdu gene cluster, but containing a *pduA* gene homolog are also present **(Fig. 1D groups 1-3)**. 

#### Conclusions

The group 0 box plot of region dissimilarities **(Fig. 1 D right)** indicates 99% of genomes had a region that almost exactly matched the Pdu gene cluster, with gene content differences ranging between 0-0.25, with a median of 0. We can conclude that the Pdu gene cluster is a core component of most *S. enterica* genomes, and that some of these Pdu gene clusters are undergoing gene/gain loss. [We explore the implications of these results in our publication pre-print](https://doi.org/10.1101/2021.05.27.446007). 
