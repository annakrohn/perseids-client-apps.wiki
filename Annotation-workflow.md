# Purpose
The [annotation editor](http://www.perseids.org/apps/annotation) allows Perseids users to identify passages of texts and then perform annotations on those passages. In particular we are interested in providing the ability to make commentaries on passages, attach a bibliography to the commentary, and associate translations with the original Greek or Latin passage, be those translations pre-existing or entered by the user at the time of annotation. The annotation interface generates from the various annotations a [JSON](http://json.org/) data structure that follows the [Open Annotation](https://www.w3.org/community/openannotation/) standard. By formatting our data as Open Annotations we make it possible for others to easily understand and potentially use the data. 

# Background
This workflow is the result of a particular effort, the Digital Milliet Project. As such, this guide is geared toward data production for that project and will provide a specific example related to the project. It will be trivial to modify the annotation form and workflow to be more generic, opening up the potential of creating any variety of annotations for many different projects and purposes.

#Workflow
##Getting Started
![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/start_screen.png)
To begin the annotation process, enter an ID for the commentary.  IDs must be unique and should be consistent for items in the same collection/grouping/project.

##Choosing a Passage
There are multiple ways to select a text for annotation.
![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/select_text.png)

* A. Search for a Text - First search for the text within Perseids by typing in the text field an author or work name. As you type you will be given options for that author or work to select from. 

![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/search_list.png) 

If you find your work, click on it and you will be given an area to select the range of text you'd like to use as your passage. Clicking on the "Retrieve passage" button will cause the span of text to appear in the large text box to the right.

* B. Enter your own Text URI - You can also identify passages by URIs, such as the citation URIs provided in the right side tool bars for Perseus texts. 

![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/perseus_uri.png)

Enter the URI in the text field beneath the text search. Upon clicking the "Select" button, the service will attempt to go out and copy the desired text and display it in the righthand text box. If the service can not obtain the text, it will give an error, but the URI for the text will still be used to identify your text passage.

* C. Enter Text Manually - If the Perseids search failed and you do not have a stable URI, it is always possible to enter the text directly in the large text box. This method will save your input with the commentary and other annotations.

##Enter Commentary and Bibliography
![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/comm_and_biblio.png)

##Choose or Enter Translations
![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/add_translations.png)

##Success
![](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/success.png)

##Resulting Data
[Sample Open Annotation JSON](https://github.com/annakrohn/perseids-client-apps/blob/master/doc/milliet/digmil.191.c1.txt)
