---
Task 5 - Experiment with RStudio and packages
---

`library()` function opens a separate window that shows all the R packages available on my device.

`search()` function shows what packages are loaded into my current session.

`?` with a function name opens up help window on the side that shows the description for the function and its examples.

To install a package from CRAN, use `install.packages()` with the package name in quotation marks as the parameter.

To load a package into the current session, use `library()` with the package name as the parameter.

To see all the functions available in a package, use `ls()` with `"package:name"` as the parameter, which will list all the functions the user can use in the package.

To call a method from a package, use `package::method()`. For example:
```{r eval=FALSE}
# the method used converts the three-letter amino acid code into its one-letter code
seqinr::a("Tyr")
# if the package is loaded into the current session
a("Tyr")
```


`words()` or `seqinr::words()` function generates a vector of all the words possible of a given `length` from the given `alphabet`. `length` is the number of letters/characters in each word, and `alphabet` is a vector of characters.
```{r eval=FALSE}
seqinr::words(length = 3, alphabet = c("A", "G", "C", "U"))
# generates a vector with all possible three-letter words with A, G, C, U
```


`data()` function loads a specific data set, if given in parameter, or lists all the data sets available or in a specified package in a separate window.

For example, `data(package="seqinr")` will list all the data sets in `seqinr` in a separate window. A data set that is in `seqinr` package is `ECH`, a forensic genetic profile allelic ladder raw data.

To load a data set using `data()`: `data("aaindex", package = "seqinr")`. This will load `aaindex` data set into the environment, which will show in the Environment tab in the upper right corner. `aaindex` is a list of 544 physicochemical and biological properties for the 20 amino-acids.
```{r eval=FALSE}
# two indices of aaindex
aaindex$FASG890101
aaindex$PONJ960101
```


To plot the data, use `plot()` function.
```{r}
# plots graph with no points
plot(aaindex$FASG890101$I, 
     aaindex$PONJ960101$I, 
     xlab = "hydrophobicity", ylab = "volume", type = "n")
# plots the points onto the graph
text(aaindex$FASG890101$I, 
     aaindex$PONJ960101$I, 
     labels = a(names(aaindex$FASG890101$I)))
```


### Using *seqinr*
```{r}
# load the package
library(seqinr)
# select a database
choosebank("swissprot")
# get list of sequence names from database
# first parameter is the listname, second is the query
mySeq <- query("mySeq", "N=MBP1_YEAST")
# get sequence of object either as vector of single character or string of multiple characters
mbp1 <- getSequence(mySeq)
# close remote ACNUC database
closebank()
# get specified protein sequence information
x <- AAstat(mbp1[[1]])
# plot data on bar graph
barplot(sort(x$Compo), cex.names = 0.6)
```

To safely check whether a package has been installed and install package if not:
```{r eval=FALSE}
if (! requireNamespace("seqinr", quietly = TRUE)) {
  install.packages("seqinr")
}
```

If simply `install.packages("seqinr")`, the package would be downloaded from CRAN every time the script is run, which will slow down the script and require internet access to run the script. By using `requireNamespace()`, the package will only download if it has not yet been downloaded.


### How to Get a Package's Information

Basic information: `library(help = packageName)`

To see available vignettes: `browseVignettes("package")`

To see all available data sets: `data(package = "name")`