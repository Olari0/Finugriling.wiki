# System Requirements

* OS - Windows, Mac OS X, Linux, BSD or Unix

* PHP - 5.3 or above

* Web Server - Apache 2.2

* Database Server - MySQL 5.5

* Instead of all of above for windows users:  [Wamp](http://www.wampserver.com/en/)


# Deployment

Installation is quite easy.

1) Clone project from github or download ZIP archive https://github.com/Olari0/Finugriling/archive/master.zip

2) Create new folder (PATH_ON_SERVER)  into document root folder. Extract files or clone project to the folder.

2a) For WAMP, just save the folder in ../WAMP/www so possibly it would look like C:\wamp\www\Finugriling.
3) Open http://SERVER_ADDRESS/PATH_ON_SERVER/install.php (could be localhost:8080/Finugrilling/install.php) and follow the instructions there.

3a) For manual installation, just import install_utf8.sql into your database server.

4) Update database configuration in db.inc.php-dist, rename it to "db.inc.php"

Installation is complete.

** For detailed instructions, see the INSTALL file **