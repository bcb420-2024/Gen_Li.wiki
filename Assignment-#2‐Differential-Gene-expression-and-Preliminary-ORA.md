## Goals:
Perform Differential expression analysis and Thresholded over-representation analysis for the normalized data from A1
* Prepare a Notebook that will perform these analysis and record the whole process

## Introduction
This journal records the Differential Gene Expression analysis and Thresholded over-representation analysis of the normalized data generated from Assignment 1. In general, the data with ID [GSE199089](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE199089)(Cheng et al. 2022), was found in the [GEO](https://www.ncbi.nlm.nih.gov/geo/) database, published by a [paper](https://pubmed.ncbi.nlm.nih.gov/35534729/)(Cheng et al. 2022). The data is mainly for comparing the differential expression of genes under different treatment of glutamine or glucose or NH4+. In the Assignment 1, the following steps were performed to process the data:

Compute quality control statistics to assess data quality
* Map the original Gene symbols (Ensembl ID) to HUGO gene symbols and deal with abnormal situations
* Clean the data by removing outliers or data with significant errors
* Apply normalization on the data and generate the data frame as required
* The data has HUGO gene symbols as its row names, sample IDs/names as its column names, each cell of the matrix contains the normalized * expression value of each gene in each sample.

In this assignment, the differential Gene expression analysis will be performed first using edgeR package, then for genes that have significant up-regulated/down-regulated genes, the Thresholded over-representation analysis will performed by using gprofiler2 package. 

## Estimate duration
* Time estimated: 10 h
* Taken 9 h
* Date started: 2024-03-12
* Date completed: 2024-03-12

## Things done:
### Using MDS plot to check if samples with different conditions cluster together or closely
* Load the normalized data from A1
* Use the codes below to generate MDS plot:
```
plotMDS(y, labels=NULL, pch = 1, top = 100,
        col = c("darkgreen", "red", "purple", "cyan", "darkblue")[
          factor(group)])  

title(main = "MDS Plot by conditions")
legend("topright", 
       legend = levels(factor(group)),
       col = c("darkgreen", "red", "purple", "cyan", "darkblue"), 
       pch = 1, 
       cex = 0.7,
       title = "Replicate condition")
```

Based on the result of MDS, samples with the same conditions cluster with each other very closely (this is exactly what we want). The legend means that if the sample is treated by nothing/glutamine/glucose/glutamine+glucose/glucose+NH4+
 

###

### Mak
* 


## Conclusion and Outlook
* 