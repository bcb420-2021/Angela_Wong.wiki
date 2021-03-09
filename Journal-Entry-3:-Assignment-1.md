## Objective:

The objective of the journal is to document my workflow and information I did not include in my assignment file. 

Time taken: 1.5 days

[Link to assignment HTML page](https://github.com/bcb420-2021/Angela_Wong/blob/main/Assignment1.html)


## Procedure:

- Find a suitable dataset of interest to be cleaned and normalized. 
- The dataset must be a bulk RNAseq data of human genes and cannot be raw data since aligning and assembling will be too technically challenging.
- Read the paper that the dataset is from.
- I will first filter out the outliers in the data and map the expression data to their corresponding HUGO symbols.
- After cleaning and mapping, I will normalize the data and plot it on graphs to show the difference before normalization and after normalization.
- Finally, I needed to answer interpretation questions from the Assignment 1 page,


## Results:

### Finding the dataset:

I knew that I wanted to do something on estrogen/estrogen receptors because I recently did an assignment in another course on the effects of estrogen on Alzheimer's Disease. I also wanted to do something related to cancer. From the lecture notes, I adapted the following code to search for a suitable dataset.

```{r eval = FALSE}
# install the packages needed if not previously installed
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
 if (!requireNamespace("GEOmetadb", quietly = TRUE))
    BiocManager::install("GEOmetadb")
 library(GEOmetadb)
 if(!file.exists('GEOmetadb.sqlite')) getSQLiteFile()
 con <- dbConnect(SQLite(),'GEOmetadb.sqlite')

# filter the results to find dataset of interest
sql <- paste("SELECT DISTINCT gse.title,gse.gse, gpl.title,",
         " gse.submission_date,",
         " gse.supplementary_file",
         "FROM",
         "  gse JOIN gse_gpl ON gse_gpl.gse=gse.gse",
         "  JOIN gpl ON gse_gpl.gpl=gpl.gpl",
         "WHERE",
         "  gse.submission_date > '2015-01-01' AND",
         "  gse.title LIKE '%estrogen receptor%' AND", 
         "  gse.title LIKE '%cancer%' AND", 
         "  gpl.organism LIKE '%Homo sapiens%' AND",
         "  gpl.technology LIKE '%HiSeq%' ",
         "  ORDER BY gse.submission_date DESC",sep=" ")

rs <- dbGetQuery(con,sql)
unlist(lapply(rs$supplementary_file,
          FUN = function(x){x <- unlist(strsplit(x,";")) ;
          x <- x[grep(x,pattern="txt",ignore.case = TRUE)];
            tail(unlist(strsplit(x,"/")),n=1)})) [1:20]
```

In the end, I chose [GSE114260](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE114260) from [this paper](https://pubmed.ncbi.nlm.nih.gov/29963233/) as my dataset. There were multiple .txt files in this study, but I decided to use the *combined_unstranded_raw_counts* file. 


### Working Through the Assignment:

#### Cleaning and Mapping

When I started going through the dataset, I noticed that it did not have the Ensembl ID for the genes, and there was a column (the first one) with the name "symbol". I was not sure if the elements in this column were HUGO symbols or just the gene names. Since the dataset did not provide any other identifier for the genes, I was confused on how to map the genes to their HUGO symbols. Thus, I first assumed that the symbol column was not the HUGO symbols and tried to convert the names into Ensembl IDs so that I then map the Ensembl IDs to the corresponding HGNC symbols. I adapted a piece of code from [biostars](https://www.biostars.org/p/430015/) that had a rough template on how to convert gene names into Ensembl ID.

During this process, I found that the names in the "symbol" column were actually the HUGO symbols, so I did not have to map the genes. However, I was already more than half way done trying to match the Ensembl IDs. I decided to finish matching the IDs. When I finished, I noticed that quite a few symbols could not map to an Ensembl ID. After trying a few methods, some of the unmatched genes had outdated/previous symbols, so I used `limma::alias2symbol()` to change the old symbols to the new, updated HUGO symbols. I then tried to map those ones again to find their Ensembl IDs. Despite that, there were still some that did not have an ID. This may be because that there were some genes that were uncharacterized human genes. Thus, I left them as is.

#### Normalizing data

I chose to use TMM normalization for my dataset. I had some issues in the calculation of the data initially, but after re-doing the code, everything in this step worked smoothly. The code I used was adapted from the lecture notes. I included a box plot, density plot, and a MDS plot of the before and after normalization. 

#### Interpretation Questions

The answers to the questions are provided in the Assignment1 files and are in **bold syntax** for better reading.


## Conclusion and Outlook:

- The most confusing step about cleaning the data was how to map the genes to the HUGO symbols and, after finding that it was pre-mapped, mapping the genes to the Ensembl ID.
- Normalizing the data was also confusing but the code from the lecture notes really helped.


## Citations:

- Ghosh, A. (2020, March 1). *Conversion of Gene Name to Ensembl ID*. biostars. https://www.biostars.org/p/430015/. 