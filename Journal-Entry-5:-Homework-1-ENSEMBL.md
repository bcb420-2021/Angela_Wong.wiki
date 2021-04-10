## Objective:

Research about an annotation data set and answer the questions for the homework assignment.

## Procedure:

- Find an annotation data set for human genes
- Record the source in the journal and add it to the list of annotations in the [student wiki](https://github.com/bcb420-2021/Student_Wiki/wiki#homework-assignment---due-march-2-2021)
- Answer the homework questions
- The data set I chose is [ENSEMBL](http://useast.ensembl.org/Homo_sapiens/Info/Index)

## Results:

1. What sort of data is it? What sort of information does it offer us?
    - ENSEMBL is a gene annotation data set that includes genome-wide determination of transcripts. It is a comprehensive source of stable human genome annotations. It has gene annotations across a number of species such as human and mouse. Annotations from Havana is combined into the Ensembl annotation in every release. Ensembl annotates with annotations from the InterPro protein family databases, by the OMIM disease, SAGE expression, and by gene family (Hubbard et al., 2002). The data set is in the process of adding annotations for worm, fly, fugu, and mosquito.

2. When and where was is published?
    - The [Ensembl genome database project](https://en.wikipedia.org/wiki/Ensembl_genome_database_project#cite_note-Yates2020-1) was launched in 1999 at the European Bioinformatics Institute. The primary citation for it is a paper published in *Nucleic Acids Research* in 2019 by [Yates et al.](https://academic.oup.com/nar/article/48/D1/D682/5613682). The gene annotation data set with new protein and cDNA sequences have been made available since the last GRCh38 genebuild in December 2013.

3. Is this annotation set updated regularly or is it a static source?
    - The database is updated every 2 to 3 months. The human gene annotations are automatically updated using the Ensembl's automatic annotation pipeline. 

4. Where can I find this data?
    - The complete data set can be downloaded from [here](http://ftp.ensembl.org/pub/) and [their FTP site](http://useast.ensembl.org/info/data/ftp/index.html)

5. How is the data formatted and released? Does it exist in some sort of standard file format?
    - The data can be downloaded in a variety of formats (e.g. FASTA for gene and protein sequences, EMBL and GenBank formats for annotations of raw genomic sequences) (Hubbard et al., 2002). All the data is into MySQL database. The data is extensively dumped in many flat file formats. 

6. What identifiers are associated with these annotations?
    - The human genes are identified with ENSG identifiers (transcripts start with ENST, exons use ENSE, and translations begin with ENSP) and are kept stable between assemblies of the human genome (Hubbard et al., 2002). 

## Conclusion and Outlook:

Finish up anything that is still missing

## Citation:

Hubbard, T. (2002). The Ensembl genome database project. Nucleic Acids Research, 30(1), 38–41. https://doi.org/10.1093/nar/30.1.38 