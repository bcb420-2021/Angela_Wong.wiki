## Objective:

The objective of this journal is to document work that I did in Assignment 2 that may not have made it in to the assignment file

## Procedure:

- To define a model design to be used for calculating the differential expression, I revisited the MDS plot from Assignment 1
- Calculate p-values for each gene in dataset
- Choose a multiple hypothesis correction method and use it to correct the p-values
- Show the amount of differentially expressed genes using an MA Plot or a Volcano plot, and visualize top hits on a heatmap
- Run a thresholded gene set enrichment analysis
    - Present the results using screenshots and tables with appropriate figure legends
- Lastly, answer the Interpretation questions

## Results:

### Differential Gene Expression

Since my original dataset had more information than I needed, I wanted to focus on the main three cell lines. The dataset included information on the control treatments that was used in the experiment (DMSO and Paroxetine), so I created a dataframe with only the cell lines I was interested in: C4.12ERaERE, MCF-7, and MCF-7aro. This new dataframe was created from the log normalized data from Assignment 1. After observing the MDS plot from created from the shortened dataset, it seemed that the estrogen treated replicates and the control replicates in the C4.12ERaERE clustered together, with little variation in expression. The MCF-7 and the MCF-7aro cell lines were quite separated. Thus, I concluded that the treatment does not affect the gene expression and only the difference in cell lines matters. 

## Conclusion and Outlook: