#Welcome to the cbServer wiki!

##Overview
This repo contains java code for a comic book API.  The goal is to be able to make calls to the API and return information related to saved cbr and cbz files on a targeted server. This project is just something that I'm playing with to be able to access my digital comics from anywhere.  The API calls still need to be defined and this document may be used to flush out those definitions.

##Objects

###Models
####Publisher
The publisher object is a simple object describing a comic book publisher.  Some examples would include Marvel, Image, DC, etc.
#####properties:
* name - name of the publisher
* logo - an image of the company logo
* foundTitles - a list of the titles found stored on the target

####Title
The title is the series title. Such as Deadpool's Secrect Secret Wars, Ultimate Spiderman or Batman New 52 Detective Comics.  While they do not necessary represent a specific character, they represent the series.
#####properties:
* name - name of series
* publisher - name of publisher
* numIssues - the number of issues found
* issues - a list of issues

####Issue
The issue is a specific cbr or cbz file. These files really should be stored expanded and with the internal folders removed. Either way, the issue should know the data format and the API can handle image extraction if necessary.
#####properties:
* number - issue number within the series
* fileType - is the file type extention (cbr, zip, cbz, folder)
* fileName - is the file name (or folder name if a folder) without the extention
* pages - a sorted list of the page names as they appear in the file or folder

###API Calls
Yikes, here it is. Time to define the magic.
#### /Publishers/
* GET - get a list of all publisher objects
* POST - add a new publisher object

#### /Publishers/{publisherName}
* GET - get the publisher with name =  publisherName
* PUT - update publisher with name = publisherName
* DELETE - delete the publisher with name = publisherName

#### /Publishers/{publisherName}/Titles
* GET - get a list of titles of the publisher with name = publisherName
* POST - add a new title to the publisher with name = publisherName

#### /Publishers/{publisherName/Titles/{titleName}
* GET - get the title with the name = titleName
* PUT - update the title with the name = titleName

#### /Publishers/{publisherName}/Titles/{titleName}/Issues
* GET - get a list of issues in the specified title
* POST - add a new issue to the specified title

#### /Publishers/{publisherName}/Titles/{titleName}/Issues/{issueID}
* GET - get the issue with corresponding issueID
* PUT - update the issue at issueID
* DELETE - delete the issue at issueID