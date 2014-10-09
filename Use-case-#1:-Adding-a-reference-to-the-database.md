Attribute | Value
--- | --- 
Use case ID | 1
Use case name | Adding a reference to the database manually
Participants | Health freelancer, client
Description | Health freelancer can add his/her clients to the system ([#6](https://github.com/myhealthcare/site/issues/6)), with the system acting as customer relationship manager. At minimal the customer's e-mail is required, with there also being fields for name, phone number, address and a text area for more info. New users are sent e-mail notifications on how to access their profile.
Trigger | Health freelancer clicks on the button "Add new client"
Pre-conditions	| Health freelancer has a personal account and is logged in. The user opens his/her cliens list under the option "Clients". A list of clients that are assigned to the specific health freelancer appear.
Post-conditions | A new client entry has been added to the database.	
Main flow | A new page appears containing a form with fields for name, phone number, e-mail, address and a text area. The user enters the customer's e-mail address and presses "Add". A confirmation text appears saying adding the client was successful. The user closes the window and the new client can be seen in the client list. The client gets an e-mail from the system saying they have been assigned to the specific health freelancer.
Alternative flow | The user tryes to submit a form without the client's e-mail address. No new clients are added. A message appears requesting the user to enter the e-mail address. No e-mails are sent by the system. 
Priority | High