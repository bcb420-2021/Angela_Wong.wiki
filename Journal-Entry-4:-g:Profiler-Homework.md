## Objective:

Complete the homework using g:Profiler to analyze the given genes and answer the homework questions.

## Procedure:

- Use the [given genes](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) in [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost)
- In g:Profiler, set "significance threshold" as Benjamini-Hochberg FDR and "user threshold" as 0.05
- The data sources that was used was GO biological process, Reactome, and WikiPathways
- Answer the [6 homework questions](https://github.com/bcb420-2021/Student_Wiki/wiki#homework-assignment---due-march-9-2021)
- For top term in each data source and more detailed information, navigate to the "Detailed Results" tab after run query
- For the number of genes in each geneset, click the double arrows beside "stats" in the Detailed Results tab
    - The number of genes in each geneset is under the "T" column and the ones from the query are under the "U" column
- To limit the size of the returned genesets, change the upper bound and lower bound of "term size"
- To figure out how many genesets contained TFEC, I downloaded the "ENGS.gmt.zip" file and searched for TFEC using its Ensembl ID "ENSG00000105967"

## Results:

1. What is the top term returned in each data source?
    - The top term for GO biological process is "immune response" with an adjusted p-value of 2.011×10-146
    - The top term for Reactome is "Immune System" with an adjusted p-value of 4.583×10-77
    - The top term for WikiPathway is "Allograft Rejection" with an adjusted p-value of 8.220×10-23

2. How many genes are in each of the above genesets returned?
    - 2326 genes labelled as "immune response"
    - 2116 genes labelled as "Immune System"
    - 89 genes labelled as "Allograft Rejection"

3. How many genes from our query are found in the above genesets?
    - 283 genes labelled as "immune response"
    - 222 genes labelled as "Immune System"
    - 33 genes labelled as "Allograft Rejection"

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
    - The top term of GO biological process and Reactome changed. For GO biological process, the top term is now "cellular response to interferon-gamma" (adjusted p-value of 6.480×10-35, 48 out of 181 genes with label in query), and the top term for Reactome is now "Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell" (adjusted p-value of 2.378×10-28, 47 out of 181 genes with label in query)
    - The top term for WikiPathways did not change.
    - Limiting the size of the returned genesets also decreased the number of returned genesets (e.g. GO biological process genesets decreased from 1252 to 795)

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
    - I think that this list represents the immunoreactive expression subtype because the most enriched genes in the query are mainly related to immune system responses.

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?
    - If the size of the genesets is limited to 5-200, there seem to be no genesets that contains TFEC.
    - Without the size limit, there are 91 GO bp genesets containing TFEC (e.g. "response to stimulus", "response to stress", "cellular response to stimulus"). There were no Reactome or WikiPathways genesets that contains TFEC.

## Conclusion and Outlook:

- Homework 2 is completed
- Still need to work on Assignment 2