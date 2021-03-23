
<!-- To position the table of contents at a particular position, include -->
<!-- the __TOC__ "magic text" -->


__TOC__


<!-- BEGIN sample entry -->

== Homework March 9nd  ==

;Objective
:Familiar with g::Profiler and answer the following questions with the gene lists proved.
What is the top term returned in each data source?

How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

How many genes from our query are found in the above genesets?

Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Which of the 4 ovarian cancer expression subtypes do you think this list represents?

Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

<div class="time-estimate">
Time estimated: 1 h; taken 1 h; date started: 2021-03-07; date completed: 2021-03-07
</div>

===Progress===

;go to g::Profiler
go to following website https://biit.cs.ut.ee/gprofiler/gost. Enter the gene lists from github into the input box and turn the setting into GO biological process, Reactome and WikiPathways in data resource. Changed Significance threshold into BH FDR. https://biit.cs.ut.ee/gplink/l/8IM4YTAsSQ the above link is the query I used.
=== Conclusion and outlook===

What is the top term returned in each data source?

*GO:0006955 is the top term for GO biological process. REAC:R-HSA-168256 is the top term for Reactome and WP:WP2328 is the top term for WikiPathways. 


How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

*There are 2326 genes in GO:0006955 term and 427 genes in my query. There are 2116 genes in REAC:R-HSA-168256 term, and  330 genes in my query.  There are 89 genes in WP:WP2328 term, and 272 genes in my query.

How many genes from our query are found in the above genesets?

*283 genes in query that are also in GO:0006955 term. 222 genes in query that are also in REAC:R-HSA-168256 term. 33 genes in query that are also in WP:WP2328 term.


Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

*The result changed for go biological pathway and Reactome. For Reactome, the top term became REAC:R-HSA-198933. For GO, the top term became GO:0071346. 


Which of the 4 ovarian cancer expression subtypes do you think this list represents?

*The 4 subtypes are mesenchymal, immunoreactive, proliferative, and differentiated. I think this list represent immunoreactive because there are many terms related to immune system in the query. 


Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

*Yes, it is found annotated in the pathways for our query. it is associated with response to stimulus(GO:0050896), response to stress(GO:0006950) and cellular response to stimulus(GO:0051716) in g:profiler. The associated pathways are dotted on the website which is easy to identify. 

g::profiler is a nice integrated platform but the data is difficult to analysis online because the dataset is quite large and take a long time for browser to process.  


----

<!-- Footnotes -->
==Notes and References==

<references />
1. https://biit.cs.ut.ee/gplink/l/8IM4YTAsSQ

2. Konecny GE, Wang C, Hamidi H, et al. Prognostic and therapeutic relevance of molecular subtypes in high-grade serous ovarian cancer. J Natl Cancer Inst. 2014;106(10):dju249. Published 2014 Sep 30. doi:10.1093/jnci/dju249



