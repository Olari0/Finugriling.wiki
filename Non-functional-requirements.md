**Usability req-s**

• Localisation into Estonian and English.

How to test: Let someone who knows these languages very well read through every text string that may be shown to users and make sure they are gramatically correct.

To ensure they are measurable: after the software is finished, all of the text that appears in the program will be exported to a separate location to make it easier to check their correctness.

**Performance req-s**

* Homepage loads in under 2 seconds in 90% of cases
* Searching from a database will not take longer than 5 seconds in 90% of cases 
* Importing a RIS file won't take longer than 5 seconds in 90% of cases
* Logging in doesn't take longer than 2 seconds in 99% of cases

How to test: Time hundreds of aforementioned operations, gather the data and check whether the results match up to the requirements.

To ensure they are measurable: Make it clear when the operation is completed to make it possible to time how long it takes to complete it.

* Using search by users won't cause any delays for other users in the system.
* Importing references doesn't cause any delays for other users.
* Optimized so it gets at least a score of 85% on Google Page Speed

* System can handle 100 000 records without slowing down the home page loading, searching and importing.

How to test: Time length for operations at a lower amount of records, compare operation time to when database is fully imported.



Technologies:
* Database: MySQL
* Back-end language: PHP
* Version control: Git
* Version control hosting: GitHub
* Server software: Apache2
* Front-End: HTML 5, CSS3, Javascript, Jquery