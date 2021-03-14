Assignment 2 progress

<!-- To position the table of contents at a particular position, include -->
<!-- the __TOC__ "magic text" -->


__TOC__


<!-- BEGIN sample entry -->

== Assignment 2 progress ==

;Objective
:  
: Apply Normalization
: Interpret, and document What are the control and test conditions of the dataset?
: Why is the dataset of interest to you?
: Were there expression values that were not unique for specific genes? How did you handle these?
: Were there expression values that could not be mapped to current HUGO symbols?
: How many outliers were removed?
: How did you handle replicates?
: What is the final coverage of your dataset?

<div class="time-estimate">
Time estimated: 10 h; taken 13 h; date started: 2021-03-14; date completed: 2021-03-16
</div>

===Progress===

;GEO interesting data 
: I wanted to learn more about brain, especially Alzheimer's disease, so I used GSE53890 as my dataset 

;Normailziation in microarray data
: I used mas5 to normalize the dataset but it is not that even in the box plot so I changed to affy.RMA normalization which produce a better box plot graph. I compare the new result with GEO2R results from soft file, I think I have a better normalization with RMA.

;Data cleaning
: I used arrayQualityMetrics package to clean the data because the min, max medium for all array looks fine. 

;Mapping is quite challenging
I use biomaRt to mapping the probelists. I used quite a long time to solve the duplication or null in probeID and make it into my graph.


;Affyio, Affy, Limma and GEOquery
: because Microarray is not covered during lecture, I searched online for the packages required for Microarray interpretation. As microarray is a bit old, there is not many tutorial about analysis.  [http://rstudio-pubs-static.s3.amazonaws.com/14438_729bb8430be242fba106c8ae3968458f.html An website],[http://www.bioconductor.org/packages/devel/workflows/vignettes/arrays/inst/doc/arrays.html bioconductor] tutorial, lecturer's github feedback and biostars forum hinted me to use limma and Affyio package. At first, GEOquery::getGEOSuppFiles provide a tar file. After untarring, cel.gz file type is quite confusing to me. I searched online and understand that cel.gz is Affymetrix data provided by microarray machine and require Affyio or Affy to parse Affymetrix data files into human readable data.[1][2]


;GEO2R
: GEO2R can analysis the SOFT file on geo database. So I use it to compare what I get and what SOFT provide. By comparing two file, I believed I normalized the dataset. [3]

The code below will normalize the dataset as SOFT provided but less phenotype data. Maybe I could parse in phenotype data or I just didnt have the phenotype data file. 
<source lang >
affy.data = ReadAffy(filenames = files)
eset.mas5 = mas5(affy.data)
</source>



=== Conclusion and outlook===

* At first, I tried to change to RNAseq database but I think apply what I learned during lecture into something else would be better. I found my people online were asking same problems as I did and I finally can understand and process microarry data. This make me more satisfied than using RNAseq and copied codes in lecture notes.
* docker is really nice, I dont need to worry about closed the app during searching. I can reopen the window with same setting remain. I started to love docker
* I am still working on intrepretting the data。 Currently I can process whole groups of microarry data. I want to divide them into groups for better analysis. 
----

<!-- Footnotes -->
==Notes and References==
<references />
1. Micorarray data parsing tutorial : http://rstudio-pubs-static.s3.amazonaws.com/14438_729bb8430be242fba106c8ae3968458f.html

2. bioconductor tutorial: http://www.bioconductor.org/packages/devel/workflows/vignettes/arrays/inst/doc/arrays.html

3. https://bcb420-2021.github.io/Bioinfo_Basics/de-genes.html#geo2r