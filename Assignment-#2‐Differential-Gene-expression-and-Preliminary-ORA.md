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

Based on the result of MDS, samples with the same conditions cluster with each other very closely (this is exactly what we want).

### Design the model & Perform the DE analysis
* Since I have 15 replicates with 5 different conditions (control/glutamine/glucose/glutamine+glucose/glucose+NH4+), it took me some time to decide which method to use. According to the [UserGuide](https://bioconductor.org/packages/release/bioc/vignettes/edgeR/inst/doc/edgeRUsersGuide.pdf) page 31 from [edgeR](https://bioconductor.org/packages/release/bioc/html/edgeR.html). I am going to use the GLM approach instead of the classic approach (they provide example for multiple replicates comparisons).
* I also need to decide which model to use for DE analysis. Since Quasi likelihood model is widely used for more complicated models and is highly recommended for bulk RNASeq experiments, I choose to use it.
* I did not find a clear instruction on how to compare multiple groups with different conditions with the control group in one function, so I just decided to compare each of them with the control group and maybe combine them later (not sure, perhaps I can just compare them separately)
* I also need to choose which method to use for the correction of multiple hypothesis testing. Actually we did not cover this part in detail in lecture, so I search for some information on Google. BH (Benjamni Hochberg) method is a widely used method that offers a good balance between controlling false discoveries and maintaining statistical power, making it suitable for a wide range of applications. Therefore, I choose to use it (also this is the recommended method from the lecture).
 

###

### Mak
* 


## Conclusion and Outlook
* 