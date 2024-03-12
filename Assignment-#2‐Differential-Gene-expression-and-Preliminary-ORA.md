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
* All threshold used for significance in the analysis are set to 0.05 (since it is a well-known and widely-used value)
* The result turns out to be pretty good, which is cool, details about the result could be found at my [R notebook](https://github.com/bcb420-2024/Gen_Li/blob/main/A2_Differential_Gene_expression_and_Preliminary_ORA/A2_Gen_LI.html)

### Visualization for the DE results
* I visualized the result with heat map and volcano plot, which I really like, so record the codes for future references:
* Codes for HeatMap
```
top_hits <- rownames(Gluvsctrl_result$table)[Gluvsctrl_result$table$FDR<0.05]
heatmap_matrix_tophits <- t(
  scale(t(heatmap_matrix[which(rownames(heatmap_matrix) %in% top_hits),])))

if(min(heatmap_matrix_tophits) == 0){
  heatmap_col = colorRamp2(c( 0, max(heatmap_matrix_tophits)),
                           c( "white", "red"))
} else {
  heatmap_col = colorRamp2(c(min(heatmap_matrix_tophits), 0,
                             max(heatmap_matrix_tophits)), c("blue", "white", "red"))
}


# Add annotations to heatmap
group_condition <- unique(group)
unique_conditioncolors <- rainbow(n = length(group_condition))
names(unique_conditioncolors) <- group_condition

annotation <- HeatmapAnnotation(df = data.frame(
  conditions = group),
  col = list(conditions = unique_conditioncolors),
  show_legend = TRUE)

Heatmap(as.matrix(heatmap_matrix_tophits),
       top_annotation = annotation, 
       name = "Value",
       cluster_rows = TRUE,
       cluster_columns = TRUE,
       show_row_dend = TRUE,
       show_column_dend = TRUE,
       col=heatmap_col,
       show_column_names = FALSE,
       show_row_names = FALSE,
       show_heatmap_legend = TRUE,
       column_title =("Top hits Glu vs Control")
)
```
* Codes for Volcano Plot
```
cols <- c("Up" = "#ffad73", "Down" = "#26b3ff", "No Significant Change" = "grey") 

genes_interest <- result %>%
  filter(symbol %in% c("SREBF1", "SREBF2", "ACLY", "ACACA", "FASN", "SCD1", "HMGCR", "LDLR"))


ggplot(data = result,
       aes(x = logFC,
           y = -log10(FDR))) + 
  geom_point(aes(colour = gene_type), 
             alpha = 0.6, 
             shape = 16,
             size = 1) + 
  geom_point(data = genes_interest,
             shape = 21,
             size = 2, 
             fill = "firebrick", 
             colour = "black") + 
  geom_hline(yintercept = -log10(0.05),
             linetype = "dashed") + 
  geom_vline(xintercept = c(log2(0.5), log2(2)),
             linetype = "dashed") +
  geom_label_repel(data = genes_interest, # Add labels last to appear as the top layer  
                   aes(label = symbol),
                   force = 2,
                   nudge_y = 1) +
  scale_colour_manual(values = cols) + 
  scale_x_continuous(breaks = c(seq(-5, 5, 1))) +
  scale_y_continuous(breaks = c(seq(0, 85, 10))) +
  labs(title = "Gene expression changes in Gln vs ctrl",
       x = "log2(fold change)",
       y = "-log10(FDR)",
       colour = "Expression \nChange") +
  theme_bw() + # Select theme with a white background  
  theme(panel.border = element_rect(colour = "black", fill = NA, size= 0.5),    
        panel.grid.minor = element_blank(),
        panel.grid.major = element_blank())
```
### Thresholded over-representation analysis
* After the DE analysis, up-regulated genes and down-regulated genes are extracted for over-representation analysis (ORA). I decided to use the g:profiler to perform the analysis (it is the easiest to use).
* A bit struggled to choose which data source to use, there are lots of options, so I decided to keep them as default. I also found that the default sources are relatively sufficient.
* It is pretty impressive that my result matches well with the what the authors did in the original [paper](https://pubmed.ncbi.nlm.nih.gov/35534729/)(Cheng et al. 2022), the lots of appearances of pathways related to transportations and localizations may indicate that there are some processes about secretion are activated. 
* gprofiler codes for future use
```
gprofiler_results_up <- gost(query = upregulated_genes ,
                          significant=FALSE,
                          ordered_query = TRUE,
                          exclude_iea = TRUE,
                          correction_method = "fdr",
                          organism = "hsapiens",
                          source = c("REAC","WP","GO:BP"))
#get the gprofiler results table
enrichment_results_up <- gprofiler_results_up$result
```

## Conclusion and Outlook
* I still find the interpretation part to be a bot difficult for me, which may indicate that I need to really improve my skills to interpret data and extract hidden information from the data.
* How to make sure that loading data succeed, cause I usually have questions about "when instructors knit my R notebook, how to make sure that they do not need to change the file path to knit the html successfully" (I tried to load from the GitHub repo directly, but no methods I found works for me). This is the same for including images directly from the GitHub repo in my R notebook. 
