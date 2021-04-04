Assignment 3 progress

<!-- To position the table of contents at a particular position, include -->
<!-- the __TOC__ "magic text" -->


__TOC__


<!-- BEGIN sample entry -->

== Assignment 2 progress ==

;Objective
:  
: Data set Pathway and Network Analysis


<div class="time-estimate">
Time estimated: 10 h; taken 23 h; date started: 2021-03-30; date completed: 2021-04-04
</div>

===Progress===
;make rnk file for GSEA 
: GSEA require protein symble rnk file otherwise there will be error so I have to reformat the data from A2 into protein symbel and saved as rnk.txt file  

;Introduction
: Review A1 commends and improve A1 figures notation.

;Normalization in microarray data
: I used mas5 to normalize the dataset but it is not that even in the box plot so I changed to affy.RMA normalization which produce a better box plot graph. I compare the new result with GEO2R results from soft file, I think I have a better normalization with RMA.

;Differential Gene Expression
: I read through Limma [1] user guide and apply DE on normalized dataset. I was struggling about the model groups. I thought groups may affect p-value but no real effect on p-value. volcano plot high light takes sometime to use ggplot2 to complete. 

the code below is to highlight in ggplot
<source lang >
ggplot(topfit,aes(x = logFC, y=B)) + geom_point() + geom_point(data= topfit[0:30,],colour='red',aes(x = logFC, y=B), size =5)
</source>

;Thresholded over-representation analysis
I used g::profiler to analysis the dataset. I was first confuse why ribosome was present by g::profiler. I thought there may be some mistake in processing. After reading through the paper again and doing the interpterion, I was realized that the REST target was study instead of REST itself. I also noticed that TF is enriched by local python script and Chip-seq. 



=== Conclusion and outlook===

* I didn't convert ensemble id into protein symble which take me a lot of time to do so in this assignment because GSEA only use protein symble.

* Enrichment map post analysis database can not download thorugh the app so I go to the website as Homework 2 to get gmt for disease however my network do not have overlap node with the drugbank gmt database. So I decided to analysis dark matter in my data.

* reference 1 procedure is quite clear and can be used in this assignment for Enrichment map analysis.
----

<!-- Footnotes -->
==Notes and References==
<references />

1. Reimand, J., Isserlin, R., Voisin, V. et al. Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. Nat Protoc 14, 482–517 (2019). https://doi.org/10.1038/s41596-018-0103-9