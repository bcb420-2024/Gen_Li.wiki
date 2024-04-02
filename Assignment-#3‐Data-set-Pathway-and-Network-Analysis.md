## Goals: 
Take the ranked data that was created in Assignment #2 and perform non-thresholded pathway analysis on it. Then visualize the results using Cytoscape and the Enrichment map.

## Introduction:
In general, the original data with ID [GSE199089](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE199089), was found in the [GEO](https://www.ncbi.nlm.nih.gov/geo/) database, published by a [paper](https://pubmed.ncbi.nlm.nih.gov/35534729/), which performs gene expression analysis of lung cancer H1299 cells in response to the presence or absence of glutamine or glucose or NH4+.

In Assignment 1, the data was processed with quality control and normalization. Also all Ensembl IDs are mapped to HUGO gene symbols. The normalized data has HUGO gene symbols as its row names, sample IDs/conditions as its column names, each cell of the matrix contains the normalized expression value of each gene in each sample. 

In Assignment 2, the differential Gene expression analysis were performed first on normalized data from Assignment 1 using edgeR package. Then all genes are sorted by the rank value calculated by the formula `(-log10(pvalue) * sign(logFC))`, which will be used in this assignment for non-thresholded gene set enrichment analysis.

## Estimate duration
* Time estimated: 10 h
* Taken 13 h
* Date started: 2024-03-31
* Date completed: 2024-04-02

## Things done:

### Non-thresholded Gene Set Enrichment Analysis
* Non-thresholded gene set enrichment analysis was conducted using the ranked set of genes from the Assignment 2. Among many methods for the Gene Set Enrichment Analysis, I decided to use the GSEA method, which is a well-known and widely-used method (Ruth also taught this in class). Two files are required for the GSEA, a rank file (.rnk) and a pathway definition file (.gmt).
* .rnk has been generated, which is the ranked gene list from A2. .gmt file can be downloaded from the [Dr.Bader’s Lab website](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/). I was confused at first, cause the newest version include some new data called PFOCR, which is not included in the example in the tutorial. I decided to use the data [Human_GO_AllPathways_withPFOCR_no_GO_iea_April_01_2024_symbol.gmt](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/Human_GO_AllPathways_withPFOCR_no_GO_iea_April_01_2024_symbol.gmt), cause more data is better than less.
* The code for downloading data from the website could be useful, record here:
```
gmt_url <- "http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/"

# list all files on the server
filenames <- getURL(gmt_url)
tc <- textConnection(filenames)
contents <- readLines(tc)
close(tc)

# get the .gmt file and download, GOBP without iea
rx <- gregexpr("(?<=<a href=\")(.*.GOBP_AllPathways_withPFOCR_no_GO_iea.*.)(.gmt)(?=\">)", contents,
               perl = TRUE)
gmt_file <- unlist(regmatches(contents, rx))
dest_gmt_file <- file.path(".", gmt_file)
download.file(paste(gmt_url, gmt_file, sep = ""), destfile = dest_gmt_file)
```

* When try to perform the analysis, weird thing happened. There are always errors returned when I try to run the GSEA from R according to the tutorial. I tried many times, tried different packages. But it is still not work. Maybe it is caused by the M1 chip of my Mac. So I decided to run GSEA locally suing the desktop application. Then more wired thing happened. I tried to run the desktop application of GSEA, it returns runtime error each time. I tried to reinstall Java and not works. So I dug up my old computer with intel chips, then GSEA works.
* The result of the GSEA is different from the result from assignment 2. Though there are maybe some of the top hits gene sets for up-regulated and down-regulated genes can be found in both the analysis from assignment 2 and analysis in this assignment, most of gene sets/pathways are quite different. I think these two results can't be compared directly, cause we use different input genes, also we use different tools with different algorithms, different thresholds etc. Many conditions are various, and also the genesets/pathways database used are also different. So, the result should not be compared directly.
* Other details can be found in the [notebook](https://github.com/bcb420-2024/Gen_Li/blob/main/A3_Data_set_Pathway_and_Network_Analysis/A3_Gen_LI.html)

### Visualization for the DSEA results
* I downloaded the Cytoscape App first, and install the EnrichmentMap, WordCloud, ClusterMaker and Autoannotate into Cytoscape. Then I tried to plot the Enrichment Map.
* When choosing the FDR q-value cutoff. I struggled a bit. Since usually we use 0.05 as the threshold, but the recommended value of the tutorial is 0.0001. Since I got the GSEA result that a few hundreds or even a thousand gene sets are significant with the FDR threshold 0.25. So I think 0.0001 would be a better choice to filter out more gene sets.
* When annotating the Enrichment Map, I am a bit confused that my clusters of gene sets are completely separated with each other without edges between them. The enrichment map annotation from the tutorial still keeps some edges between clusters. Maybe it is caused by the tight FDR cutoff. But I decided to continue with this, since the enrichment map looks good and the scale of the map is good.
* Add legends manually. I used to expect that there are some automatic legends functions.
* Have no idea about what to do to collapse the network to a theme network. But I realized that there is a [paper](https://www.nature.com/articles/s41596-018-0103-9) assigned to be read. I followed it to create the theme network.

### Interpretation and Post analysis
* Since the model that data is used for is studying the relationship between the expression level of genes for fatty acid and cholesterol synthesis and the consumption of glucose and glutamine, and I learned from the [paper](https://www.jci.org/articles/view/15593) that under the physiological conditions, lipid levels are mainly regulated by sterol regulatory element-binding proteins (SREBPs). Therefore, I decided to add drugs that regard SREBPs as targets into the post analysis. I looked up the target SREBPs DrugBank, and decided to add Doconexent, Fish Oil and Omega-3 fatty acids to the enrichment map (three drugs that target at SREBPs). 
* These three drugs only shared some genes with the pathway-“Metabolism of steroids”. This makes sense cause cholesterol is the sole precursor of steroids. But I expected to see something better.
* Other details can be found in the [notebook](https://github.com/bcb420-2024/Gen_Li/blob/main/A3_Data_set_Pathway_and_Network_Analysis/A3_Gen_LI.html)

## Conclusion and Outlook
* I also want to try the other two analysis mentioned in the last part of the assignment (the detail about a gene set and dark matter)
* Automation of GSEA and Cytoscape could be tried
