## Objective

The goal of this journal is to practice using GSEA and answer the homework 3 questions

[Link to assignment HTML page](https://github.com/bcb420-2021/Angela_Wong/blob/main/A3_AngelaWong.html)

## Procedure

- Answer the homework questions and update results
- GSEA analysis parameters: 
    - Gene sets database: from [Bader Labs](http://download.baderlab.org/EM_Genesets/) March 01, 2021 GO BP, no IEA, and pathways
    - Number of permutations: 1000 (Default)
    - Ranked List: [MesenvsImmuno_RNASeq_ranks.rnk](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
    - Maximum gene set size is 200
    - Minimum gene set size is 15 (Default)
- After GSEA analysis, I navigated to the folder where I saved the results and opened "index.html" for the complete report. I opened the detailed results for the positive and negative ranking by clicking on the respective "enrichment results in html". 

## Results

1. Explain the reasons for using each of the above parameters.
    - The Bader Lab .gmt file is the list of genesets that is used to compare with the ranked file input to detect significantly enriched genesets. GSEA calculates an enrichment score and ranks them. The file I downloaded only contains GO BP and pathways because I am only interested in the biological processes that are significant, instead of the biochemical functions and cellular localizations. The file also does not include IEA annotations, which may not be accurate as they are manually determined.
    - The ranked mesenchymal-immunoreactive file I downloaded from the student wiki is the input data for the GSEA analysis. GSEA will take this file and find genesets that are enriched.
    - The limit for the geneset size is 200 to 15 to filter out the general processes and pathways that contain a large number of genes and to speed up the analysis process. These large genesets are not as informative due to their size. 
    - Geneset permutation is used to calculate the enrichment scores for the genesets, which are then used to create a null distribution. The significance of the actual enrichment score is then calculated using the null distribution.

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? (Click on 'Details...' beside geneset name for more information)
    - Top geneset for Mesenchymal subtype: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
        - Normal p-value: 0.0
        - ES: 0.8635254
        - NES: 2.5616663
        - FDR: 0.0
        - The top gene associated with this geneset is FBN1 (rank 4 in gene list with a rank metric score of 32.400)

    - Top geneset for Immunoreactive subtype: HALLMARK_INTERFERON_ALPHA_RESPONSE
        - Normal p-value: 0.0
        - ES: -0.85694104
        - NES: -2.91504
        - FDR: 0.0
        - The top gene associated with this geneset is PROCR (rank 1960 in gene list with a rank metric score of 2.513)

## Conclusion and Outlook

Finish up anything that is still missing.