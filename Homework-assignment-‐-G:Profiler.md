## Goals:
Use this list of genes: [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as your query set and run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the parameters:

Data sources : Reactome, Go biologoical process, and Wiki pathways
Multiple hypothesis testing - Benjamini hochberg

## Estimate duration
* Time estimated: 2 h
* Taken 2 h

## Things done:
Run the g:Profiler with the parameters indicated above. 

### Questions to answer

#### What is the top term returned in each data source?
- For GO:BP data source, I got the GO term with ID GO:0002376, which is immune system process.
- For Reactome data source, the top return is REAC:R-HSA-168256 (Immune System)
- For WikiPathways, the top return is WP:WP3945 (TYROBP causal network in microglia)

#### How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

- For GO:0002376, it has 2776 genes in total
- For REAC:R-HSA-168256, it has 2052 genes in total
- For WP:WP3945, it has 60 genes in total


## Conclusion and Outlook
* Ms




