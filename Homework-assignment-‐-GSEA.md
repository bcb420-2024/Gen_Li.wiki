## Goals:
Perform a GSEA pre-ranked analysis with the given ranked gene list to compare mesenchymal and immunoreactive ovarian cancer subtypes.

## Estimate duration
* Time estimated: 2 h
* Taken 2 h

## Things done:
### Parameters to use:
- [Mesenchymal vs immuno](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk).
- [Genesets from the baderlab geneset](http://download.baderlab.org/EM_Genesets/) containing GO biological process, no IEA and pathways.
- Maximum geneset size of 200
- Minimum geneset size of 15
- Gene set permutation

### Explain the reasons for using each of the above parameters
- For the ranked gene list and Genesets, they are provided, we just use them as required.
- For the Maximum gene set size of 200, we use it cause 200 is a practical compromise between statistical power, computational efficiency, and biological relevance. A too large gene-sets may be too generic to be informative. It could correspond to higher level terms such as ‘cell’, ‘plasma membrane’ or ‘biological process’.
- For minumum geneses size of 15, cause GSEA statistics will not be reliable for gene-set containing a small number of genes.
- For number of permutations, the number of permutations is the number of times that the gene-sets will be randomized in order to create a null distribution to calculate the FDR. I just use it as default value (1000).

### What is the top gene set returned for the Mesenchymal subtype? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

#### Mesenchymal subtype
- **Top gene set:** HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION \
- **Pvalue:** 0.0 \
- **ES:** 0.8653797 \
- **NES:** 2.557222 \
- **FDR:** 0.0 \
- **Leading edge genes number:** 82 \
- **Top gene:** FBN1 


#### Immunoreactive subtype
- **Top gene set:** HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE \
- **Pvalue:** 0.0 \
- **ES:** -0.8557666 \
- **NES:** -2.8833098 \
- **FDR:** 0.0 \
- **Leading edge genes number:** 58 \
- **Top gene:** GBP4 

## Conclusion and Outlook
* Keep working...



