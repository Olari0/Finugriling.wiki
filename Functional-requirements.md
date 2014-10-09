The aim of this project is to have a web-based reference management system for managing a bibliographic database of Finno-Ugric linguistics. 

Currently there are two databases:
1) BSU is a bibliography database that was created in 1990s, originally as a stand-alone DOS program. The database contains about 75000 entries. 
2) URBIS is database created at the Library of the University of Tartu(http://www.utlib.ee/ee/kataloogid/biblioserver), containing about 13 000 entries. The software that was used to create URBIS is out-dated, the library wishes to close the server and to get rid of the database. 

The Institute of Estonian and General Linguistics would like to take over the two databases and make them accessible through a web-based reference management system.

The databases are being mainly used by linguistics to search for references, add references or do research on references. The databases contain information about the authors, detailed information about the books where the references are used and also the ability to easily search for references in the vast database. 

The completed solution would be one database that would have the following:

* Ability to identify the user. Users have to have an ability to create an account and log in. [Issue](https://github.com/Olari0/Finugriling/issues/5) [Use case](https://docs.google.com/document/d/1nzAPNUqqVKD30aTjwkRDqhShpq4E4NMhnVb_6s2Senw/edit?usp=sharing/)
* Ability to use basic and advanced search options to browse the entries. [Issue](https://github.com/Olari0/Finugriling/issues/7) [Use case](https://docs.google.com/document/d/1JuPhN3oSa_d-SUlTOM25YHH4pgnrhLWt0-YSJECPc7A/)
* Ability to add references. [Issue](https://github.com/Olari0/Finugriling/issues/6) [Use case] (https://docs.google.com/document/d/1vq4acCyAZvr9JePcJinkQ289HZDcBvchWeZ2K-0kwbg/edit?usp=sharing)
* Ability to import reference. [Issue](https://github.com/Olari0/Finugriling/issues/6) [Use case] (https://docs.google.com/document/d/13G4imoxgkJFjC47jzZ5s9MMYVIhCb5mkxI4diLY7dkw/edit?usp=sharing)
* Ability to edit, delete references; depending on account access level (explained further down). [Issue](https://github.com/Olari0/Finugriling/issues/6) [Use case] (https://docs.google.com/document/d/1gkbbo0hw-tTyb8mikPurhLP0qQF4pQQmlxwrFo4t2jI/edit?usp=sharing)
* Ability to export references; depending on account access level (explained further down). [Issue](https://github.com/Olari0/Finugriling/issues/6) [Use case] (https://docs.google.com/document/d/1E-rL1j6Ufh7cftJu4jzMevlTVpaHF3DIjvp9OJ-GluI/edit?usp=sharing)
* Options to import references in RIS. [Issue](https://github.com/Olari0/Finugriling/issues/9) [Use case] (https://docs.google.com/document/d/13G4imoxgkJFjC47jzZ5s9MMYVIhCb5mkxI4diLY7dkw/edit?usp=sharing)
* Options to import references in BibTex formats. [Issue](https://github.com/Olari0/Finugriling/issues/11) [Use case] (https://docs.google.com/document/d/13G4imoxgkJFjC47jzZ5s9MMYVIhCb5mkxI4diLY7dkw/edit?usp=sharing)
* Front-end user interface available in Estonian & English. [Issue](https://github.com/Olari0/Finugriling/issues/13)
* Options to export references in RIS. [Issue](https://github.com/Olari0/Finugriling/issues/9) [Use case]  
* Options to export references in BibTex formats. [Issue](https://github.com/Olari0/Finugriling/issues/11) [Use case]  
* Ability to bookmark references by all accounts, each account has their own bookmarks [Issue](https://github.com/Olari0/Finugriling/issues/14)
* Different levels of users should have different access rights to information and functionality:
Admins can delete/add/edit users and references.
Regular accounts can only add references. [Issue](https://github.com/Olari0/Finugriling/issues/5)
* The application has to be usable with all most commonly used web browsers (IE 10+, Chrome 37+, Firefox 32+) 
* System supports UTF-8 because cyrillic symbols are also used by the system.
* Use MySql for database management.

