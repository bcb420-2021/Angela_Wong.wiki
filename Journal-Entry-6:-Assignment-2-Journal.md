## Objective

The objective of this journal is to document work that I did in Assignment 2 that may not have made it in to the assignment file.

Time taken: ~3 days

Link to .Rmd file: [Assignment 2](https://github.com/bcb420-2021/Angela_Wong/blob/main/A2_AngelaWong.Rmd)

Link to .html file: [Assignment 2 HTML](https://github.com/bcb420-2021/Angela_Wong/blob/main/A2_AngelaWong.html)

## Procedure

- To define a model design to be used for calculating the differential expression, I revisited the MDS plot from Assignment 1
- Calculate p-values for each gene in dataset
- Choose a multiple hypothesis correction method and use it to correct the p-values
- Show the amount of differentially expressed genes using an MA Plot or a Volcano plot, and visualize top hits on a heatmap
- Run a thresholded gene set enrichment analysis
    - Present the results using screenshots and tables with appropriate figure legends
- Lastly, answer the Interpretation questions

## Results

### Differential Gene Expression

Since my original dataset had more information than I needed, I wanted to focus on the main three cell lines. The dataset included information on the two treatments, Paroxetine and Paroxetine+E2, done on the MCF-7aro cell line that was not mentioned in the paper. Since the main treatments in the paper were DMSO as the control and E2 as the experimental treatment, I decided to focus on the cell lines that had those two treatments and remove the replicates that had the Paroxetine related treatments. 

For the p-value calculations, I used Quasi Likelihood from `edgeR` to calculate the differential expression for my data because it was the recommended method to use for RNAseq experiments. I followed the code from the lecture slides. However, there was an error that said `Unable to map 442 of 15113 requested IDs`. At first, I thought the 442 was the gene symbols that I could not match to an ENSEMBL ID from Assignment 1, but after checking the number of genes that could not match, it turns out that it was not the same. Since I already calculated `edgeRExp` from my Assignment 1, I re-used it in the code below. 
```{r eval=FALSE}
dispersion <- edgeR::estimateDisp(edgeRExp, model_design)
dispersion <- edgeR::calcNormFactors(dispersion)
fit <- edgeR::glmQLFit(dispersion, model_design)
differential_expression <- edgeR::glmQLFTest(fit, coef = 'samples$cell_typeMCF-7aro')
data.frame(edgeR::topTags(differential_expression))
```
I could not figure out why the code did not work, since it was adapted from the lecture notes. Nothing seemed to be wrong at a glance, so I decided to use `limma` instead because that was another option mentioned in the lecture. 
```{r eval=FALSE}
fit <- limma::lmFit(expData, model_design)
bayes_fit <- limma::eBayes(fit, trend = TRUE)
differential_expression <- limma::topTable(bayes_fit, coef = 2, 
                                           adjust.method = "BH", 
                                           number = nrow(expData))
# order by p-values
differential_expression <- differential_expression[order(differential_expression$P.Value),]
head(differential_expression)
```
However, I remembered that I removed 6 columns that were associated with Paroxetine treatments, which I did not account for in the code. I was still using the variable `edgeRExp` that still had the Paroxetine data from Assignment 1. After re-assigning the variable to the updated value `edgeRExp <- edgeR::DGEList(counts = filtered_data_matrix[,1:12], group = samples$cell_type)`, everything worked out.

Another issue that came up during this part of the assignment was the MA plot. I decided to use a MA plot to visualize the differentially expressed genes; however, either errors popped up constantly when I tried using the code from the lecture notes, or the MA plot did not look as I intended. The error messages were not very clear, so I had a hard time deciphering what went wrong. At some point, the code finally worked, but the points that I wanted to highlight were spread out around the plot in a blob. After trying for a long time to solve the issues on my own, I decided to consult a friend who had taken the course before for help. After fixing the code according to her suggestions and tips, the code worked and the plot turned out the way I wanted it to. 

At the end of this section, there were 2482 up-regulated genes and 2711 down-regulated genes out of the 5193 significant genes. 


### Thresholded Over-Representation Analysis

When I was running the text file query in g:profiler, there were some genes that matched to multiple different Ensembl IDs with different number of GO annotations: AARSD1, ACTL10, ARL17A, CACNB4, CBWD3, CHN2, CSNK1E, CYB5RL, DDX11L2, DGCR5, ELFN2, F8A1, FOXP1, GPR89B, GTF2H2, GTF2IRD2B, HIST1H2AK, HIST1H2BC, IRS4, KRT222, MAGED4, MIEF1, NDUFB8, PCDHB2, POLR2J3, PRICKLE2-AS1, RGS5, RPP14, RPP21, SERF1A, SFTA3, SGK3, SLC35D2, SNORA63, SNORA70, SNORA72, SNORD28, SNORD30, SNORD33, SNORD38B, SNORD63, SNORD81, TMSB15B, ZNF585B, ZNF747, and ZNF883. Some had GO annotations and some did not, so I ran the query twice for each file, once with the ambiguous genes (choosing the Ensembl ID with the most GO annotations) and another time without any of the ambiguous genes. The results with and without the ambiguous genes were different from each other. There were also a number of genes that did not have any GO annotations: DDX11L2, DGCR5, PRICKLE2-AS1, SFTA3, SNORA63, SNORA70, SNORA72, SNORD28, SNORD30, SNORD33, SNORD38B, SNORD63, and SNORD81. In both runs, I did not include these genes because including them did not seem make a difference. 

### Interpretation Questions

The top terms I got from the over-representation analysis were not mentioned in the paper. However, the top terms can still be related to the findings and conclusions made in the paper.

### Compile HTML in Docker

```
docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A2_AngelaWong.Rmd',output_file='/home/rstudio/projects/A2_AngelaWong.html')"
```

## Conclusion and Outlook

- Need to make a note of all the changes made to the data and the variables used (whether or not they were re-assigned)
- To cite code that is not my own (without a link to the original code): add comment in code chunk indicating not original
- `apply()` is a useful function to use if highlights/classification is needed to for values in a dataframe (can go row-by-row or column-by-column and can define specific function to classify the terms)