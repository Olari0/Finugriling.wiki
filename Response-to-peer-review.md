[Their review](http://paste2.org/yb2bJt8v)

### Installation test issues
We fixed the errors we had in the guide and took the recommendations into account. 
The wamp directory is actually correct, the "WAMP/apache/htdocs/Finugriling" is for XAMPP.
Password being a required field is refbase's weird default requirement, can't change the installation file itself.

### Acceptance test 
Optimized according to page speed recommendations to increase the score.

Refbase's built-in language support only allows language select for all non-logged in users, so individual non logged in users sadly can't change it and it's pretty much impossible to add.

Changed the HTML specification in the requirements.

### Code review response

For CSS the Foundation front-end framework is used, so trying to change it would lead to more errors and the current ones are very minor and as much of the result of the validator not being able to parse it well.

Long url addresses are the way refbase works by default, since it's such a huge system we're not really comfortable with messing around with the way queries are tied into links.

We fixed the minor translation issues.

The client's current solution doesn't have a favicon and they didn't request one so we're not planning to add one.

In the include.php file, the .css files are loaded first.

We will delete the install file after its use when it's in the clients real environment.

All the other issues are once again due to the main framework we use, Refbase, and the way it's been coded. Making drastic changes isn't worth it because it will create other issues and is too time consuming.