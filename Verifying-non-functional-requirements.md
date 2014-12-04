###Verify performance requirements
Compatibility with various browsers:

We used www.browserstack.com to test compatibility with various browsers. Here are the results: 

http://www.browserstack.com/screenshots/1651d208b8989f392c1d9c267257939577a6a794

The web site is compatible with all the latest browsers. 

Tested the website speed with pingdom.com 

The results were: 
http://imgur.com/2rdS5j2

As can be seen the site is opened in less than 2 seconds. 

###Verify usability requirements


We asked five end users to do the following 5 use cases:

* Use case 1: Add a new citation. We provided them with a test user account for it. 
* Use case 2: Use simple search to find the citation you added. 
* Use case 3: Use Advanced search to find the citation you added.  
* Use case 4: Save the citation with .pdf.
* Use case 5: Export the citation to Excel/Openoffice (.odf formaat)

Users need to have adobe reader for use case 4 and excel/openoffice for use case 5. If they don't have them then they need to let us know and then they can skip those use cases. 

### Feedback
The feedback we got was generally positive. It was easy to log in and add a new record. All users were successfully able to do all the use cases that they were assigned. 

One thing that was noted too was that if the user does something wrong then the error message that alerts the user about it appears below the title of the page and it is black not red. It was requested that it would be red because that way it would be more visible to the users if they cause erroneous situations. 

One user found a scenario that current refbase can't properly handle. The citation was between pages 69-78 and she put page 70 to the search. Search did not reveal anything. Turns out in refbase you need to correctly put the pages 69-78 or it won't find anything for you.

One user actually found a bug. When saving the citation with .pdf and she had a ä in the record name then it wasn't saved properly and the ä was shown weird. 