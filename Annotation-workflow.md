# Purpose
The annotation workflow allows Perseids users to identify passages of texts and then perform annotations on those passages. In particular we are interested in providing the ability to make commentaries on passages, attach a bibliography to the commentary, and associate translations with the original Greek or Latin passage, be those translations pre-existing or entered by the user at the time of annotation. The annotation interface generates from the various annotations a [JSON](http://json.org/) data structure that follows the [Open Annotation](https://www.w3.org/community/openannotation/) standard. By formatting our data as Open Annotations we make it possible for others to easily understand and potentially use it. 

# Background
This workflow is the result of a particular effort, the Digital Milliet Project. As such, this guide is geared toward data production for that project and will provide a specific example related to the project. It will be trivial to modify the annotation form and workflow to be more generic, opening up the potential of creating any variety of annotations for many different projects and purposes.

#Workflow
##Getting Started
![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/start_screen.png)
The [annotation editor](http://www.perseids.org/apps/annotation) 

##Choosing a Passage
![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/select_text.png)

##Enter Commentary and Bibliography
![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/comm_and_biblio.png)

##Choose or Enter Translations
![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/add_translations.png)

##Success
![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/success.png)

##Resulting Data
[Sample Open Annotation JSON](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/digmil.191.c1.txt)
