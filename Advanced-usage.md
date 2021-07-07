# Examples of different searches with `find_regions`

Search for regions to 2,000 bp upstream and 18,000 bp downstream of a seed gene.

```
GeneGrouper -d /path/to/main_directory -n search_results \
find_regions \
-f /path/to/query_gene.fasta -us 2000 -ds 18000
```

Restrict regions to those containing a seed gene with >=70% identity and >=90% coverage to the query gene.

```
GeneGrouper -d /path/to/main_directory -n search_results \
find_regions \
-f /path/to/query_gene.fasta -i 70 -c 90
```

Allow for up to one region extracted per genome.

```
GeneGrouper -d /path/to/main_directory -n search_results \
find_regions \
-f /path/to/query_gene.fasta -hk 1
```

Repeat the region grouping procedure 2 times.

```
GeneGrouper -d /path/to/main_directory -n search_results \
find_regions \
-f /path/to/query_gene.fasta -re 2
```

Do all the above in one search

```
GeneGrouper -d /path/to/main_directory -n search_results \
find_regions \
-f /path/to/query_gene.fasta -us 2000 -ds 18000 -i 70 -c 90 -hk 1 -re 2 
```

# Examples of different group visualizations using `visualize`

Visualize all members within group label 0

```
GeneGrouper -d /path/to/main_directory -n search_results \
visualize --visual_type group --group_label 0
```