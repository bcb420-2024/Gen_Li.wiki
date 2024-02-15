## Goals:
Select recently published Bulk RNAseq Human RNA data that has finished the pre-processing from GEO
## Estimate duration
* Time estimated: 2 h
* Taken 3 h
* Date started: 2024-02-14
* Date completed: 2024-02-15

## Things done:
### Do the initial search for the dataset
* Since I am interested in the Lung cancer, I tried to search for lung cancer entries in the [GEO](https://www.ncbi.nlm.nih.gov/geo/)
* I entered `GEO DataSets Database` to look further, to reduce the number of datasets that I need to review, I add filters to the result:
- I restrict the data to be Homo sapiens data
- I restrict the data to be data published from 2020/01/01 to 2023/05/31
- I require the data to have supplementary file in .txt format
- I restrict the sample count to be from 5 to 10000
- I require that the data should comes from `Expression profiling by high throughput sequencing`
* with all these filters I had 248 datasets to review, which is relatively reasonable
* there are some datasets without clearly-linked publications, I will not use them
* Also there are some datasets that has too complicated supplementary data without clear annotations (the file name has no useful information), I will not use them
* I found a dataset whose ID is [GSE199089](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE199089), which seems like fulfil all the requirements

### Make sure GSE199089 is a good choice
* I explore the paper and found that GSE199089 is a dataset from RNA sequencing
* It is a raw counts matrix for expression of genes in each sample
* It has a clear publication related to it
* The publication comes from `Nature Metabolism`, which is reliable
* The paper is published in 2022, which is relatively new
* Download the data and found that the data is a matrix whose row names are genes, column names are samples. The counts in the matrix are integers 
* The paper aims to explore the response of lipogenic genes (in lung cancer H1299 cells) to absence vs. presence of glutamine (Gln) or glucose (Gluc) or NH4+
* Go through the [paper](https://pubmed.ncbi.nlm.nih.gov/35534729/) and learn that 15 samples are included in the project, which are Gln1, Gln2, Gln3, Glu1, Glu2, Glu3, Glu_Gln_1, Glu_Gln_2, Glu_Gln_3, Glu_NH4_1, Glu_NH4_2, Glu_NH4_3, ctrl1, ctrl2, ctrl3 
* 58395 genes are included in the raw counts matrix, which is a relatively good coverage
* It has both control groups and groups with different conditions

### Put the link to the dataset on to [Wiki page](https://github.com/bcb420-2024/Student-wiki/wiki/BCB420--2024-Student-Wiki#user-content-Assignment_1__Sign_up_page)


## Conclusion and Outlook
* The initial selection of data is finished





