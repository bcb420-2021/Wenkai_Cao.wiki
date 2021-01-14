
<!-- To position the table of contents at a particular position, include -->
<!-- the __TOC__ "magic text" -->


__TOC__


<!-- BEGIN sample entry -->

== Journal 1  ==

;Objective
: submit issue in the Student Wiki repo
: Set up your Student Wiki Page in the repo that you get added to.
: Start your course journal on your repo wiki.
: Add links to your wiki and repo to the main Student Wiki page (Links to an external site.)
: download and install docker (Links to an external site.)
: create a new image and container from the bcb420 Dockerfile
: Document your progress as a new entry in your journal

<div class="time-estimate">
Time estimated: 2 h; taken 4 h; date started: 2021-01-07; date completed: 2021-01-14
</div>

===Progress===

;student site
: summitted issues and start go through the starting materials. added links into main Student wiki site.

;docker
: download the docker desktop app and allow using hyper-V. in windows powershell run the following command to install image for r studio:

<source lang >
docker run -e PASSWORD=changeit --rm \
  -v ${PWD}:/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2021
</source>


;start journal on github wiki
: document the whole assignment process on github and try difference between MediaWiki and github wiki.



=== Conclusion and outlook===

* github wiki has different edit mode, use MediaWiki for this course instead of markdown.

* docker is hard to set up but after learning the idea behind docker, docker has good potential for development and team project sharing. It may be also safer than run directly on local machine. Also file need to store in local file pathway to avoid restart data lose. 

----

<!-- Footnotes -->
==Notes and References==
<references />
1. https://bcb420-2021.github.io/R_basics/r-install.html#r_docker

2. https://hub.docker.com/

3. https://www.mediawiki.org/wiki/Help:Editing_pages
