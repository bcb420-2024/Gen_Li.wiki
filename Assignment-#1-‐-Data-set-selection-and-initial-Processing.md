## Goals:
Confirm which data to use and perform initial processing on the data:
* Prepare a Notebook that will produce a clean, normalized dataset

## Estimate duration
* Time estimated: 10 h
* Taken 5 h
* Date started: 2024-02-15
* Date completed: 2024-02-15

## Things done:
### Double check the dataset according to the criteria in the assignment instruction
* Got the data from [GEO](https://www.ncbi.nlm.nih.gov/geo/)
* With good coverage (58395 genes)
* Not much older than ten years (published in 2022);
* With sufficient numbers of replicates (15 replicates)
* Collected under interesting conditions (absence vs. presence of glutamine (Gln) or glucose (Gluc) or NH4+)
* Contains at least 2 classes, or conditions to enable differential expression calculation (Gln, Glu, Gln/Glu, Glu/NH4+, control)
* Mapped to unique human gene identifiers (all genes are mapped to Ensembl IDs)
* The data comes from human lung cancer cell line H1299
* The data comes from RNA-sequencing
* Confirm the data [GSE199089](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE199089) is a good choice
* Claim the dataset on the dataset signup page of the [Student Wiki](https://github.com/bcb420-2024/Student-wiki/wiki/BCB420--2024-Student-Wiki)
### Download data
* Use the package [GEOquery](https://bioconductor.org/packages/release/bioc/html/GEOquery.html) to download the dataset directly from the database [GEO](https://www.ncbi.nlm.nih.gov/geo/). The data downloading codes could be useful in the future:
```
# Check if the data has been downloaded to the current wording directory, if yes, the data will not be re-downloaded, if not the data will be downloaded into a newly-created directory
download_dir <- file.path(getwd())
dataset <- "GSE199089"


if (!file.exists(file.path(download_dir,dataset))) {
  print(paste("Downloading Data from GEO to", getwd()))
  getGEOSuppFiles(dataset, makeDirectory = TRUE, baseDir = getwd())
  print("Successfully downloaded!")
  
} else if (
  file.exists(file.path(download_dir,dataset)) 
  && file.exists(file.path(download_dir, dataset, 
                           paste(dataset, "_raw_counts.txt.gz", sep="")))) {
  print(paste("The data has already been downloaded in", getwd()))
}
```
* The data is loaded by `read.table()` function, and the details of the data could be displayed by `kable(expression_matrix[1:15,1:15], format = "html", align = 'c')`

### Assess and clean and map the data
* Check if there are negative values, NA, duplicated Genes in the expression matrix. Codes used recorded here:
```
# Check if there are negative values in the matrix
if (sum(expression_matrix < 0) != 0) {
  print("There are negative values in the matrix")
} else {
  print("No negative values found")
}

# Check if there are any NA value
if (any(is.na(expression_matrix)) == TRUE) {
  print("There are NA values in the matrix")
} else {
  print("No NA values found")
}

# Check if there are duplications in the Genes
if (length(rownames(expression_matrix)[duplicated(rownames(expression_matrix))]) == 0) {
  print("No Gene duplication")
} else {
  print("Gene Duplications found")
}
```
* The gene symbol in the expression matrix are Ensembl IDs, which need to be mapped to the HUGO gene symbols, which was maintained by the HUGO Gene Nomenclature Committee ([HGNC](https://www.genenames.org/)). I ause the package [biomaRt](https://bioconductor.org/packages/release/bioc/html/biomaRt.html) to map the symbols. Main codes are recorded:
```
ensg_ids <- rownames(expression_matrix)

#check to see if converted_ids.rds file exists
converted_file <- "converted_ids.rds"
if(file.exists(converted_file)){
  conversion <- readRDS(converted_file)
} else {
  
  # Convert Ensembl to HUGO
  conversion <- getBM(
    attributes = c("ensembl_gene_id","hgnc_symbol"), 
    filters = c("ensembl_gene_id"), 
    values = ensg_ids, 
    mart = ensembl)
  
  saveRDS(conversion, converted_file)
}
```

* After mapping, also need to check if there are mistakes for the mapping. Mainly check genes that do not have the proper mapping to the HUGO symbol or valid Ensembl ID:
```
# Genes that do not have valid Ensembl IDs in the biomaRt dataset
nrow(expression_matrix) - length(which(rownames(expression_matrix) %in% conversion$ensembl_gene_id))

# Number of genes that has valid Ensembl ids but no proper mapping to HUGO symbol
sum(conversion$hgnc_symbol == "")

removed_blank_hugo <- conversion[!conversion$hgnc_symbol == "",]

# Check if one Ensembl map to multiple HUGO
one2mul <- removed_blank_hugo[duplicated(removed_blank_hugo$ensembl_gene_id),]

# Check if multiple Ensembl map to one HUGO
mul2one <- removed_blank_hugo[duplicated(removed_blank_hugo$hgnc_symbol),]
```

### Normalization
* Remove genes with low counts, specifically, I am going to filter the genes by counts per million (CPM). Exclude low counts with threshold 6.
* I use density plot to see the distribution of the data before/after removing low counts and before/after normalization. Codes used recorded here:
```
# define the function for plotting of density plot 
plot_density <- function(input_matrix, title) {
  counts_density <- apply(log2(input_matrix), 2, density)
  #calculate the limits across all the samples
  xlim <- 0
  ylim <- 0
  
  for (i in 1:length(counts_density)) {
    xlim <- range(c(xlim, counts_density[[i]]$x))
    ylim <- range(c(ylim, counts_density[[i]]$y))
  }
  cols <- rainbow(length(counts_density))
  ltys <- rep(1, length(counts_density))
    
  
  # to initialize the plot 
  plot(counts_density[[1]], xlim = xlim, ylim = ylim, type="n",
    ylab="Smoothing density of log2-CPM",
    main=title, cex.lab = 0.85)
  
  #plot each line
  for (i in 1:length(counts_density)) {
    lines(counts_density[[i]], col=cols[i], lty=ltys[i])
  }
  
  #create legend
  legend("topright", colnames(input_matrix), col=cols, lty=ltys, cex=0.75,
         border ="blue", text.col = "green4", 
         merge = TRUE, bg = "gray90")
}
```
* Chose to apply the TMM (Trimmed Mean of M-values) normalization technique to my data, since TMM is sample-based, and the data comes from the research is focusing on the difference between samples. 
* The normalization uses package edgeR

## Conclusion and Outlook
* The final coverage of my dataset is 13930 genes in the end, still 15 samples included in the dataset
* I want to try some other normalization techniques





