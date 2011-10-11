The goal is to create a copy of the warmshowers.org website on a PC running Linux (Ubuntu 11.04)  

## Summary of Steps to Perform

* install Apache server
* install MySQL database
* install PHP
* configure VirtualHost
* import warmshowers.org Drupal files
* import warmshowers.org MySQL database
* import warmshowers.org data files
* create User
* enable Google Maps
* enable email

### install LAMP

The first three steps can be covered by installing LAMP.  LAMP (**L**inux **A**pache **M**ySQL **P**HP) is a software bundle that provides the main components of a web server.

First _tasksel_ must be installed (_tasksel_ is a tool that installs multiple related packages onto your system):  
_sudo apt-get install tasksel_

Now install LAMP:  
_sudo tasksel install lamp-server_

To get the proper redirection of webpages the rewrite function in Apache2 must be enabled:  
_sudo a2enmod rewrite_

Create a username and password for MySQL.  
First login to MySQL:  
_mysql -u root -p_  
At the _mysql>_ prompt create username (root) and password (xxxxxxxx):  
_set password for 'root'@'localhost' = password('xxxxxxxx');_

Reload and Restart the server:  
_sudo /etc/init.d/apache2 reload_  
_sudo /etc/init.d/apache2 restart_

Verify that the server is alive by typing into your browser:   
_http://localhost_  
The correct response displays the phrase **It Works!**


### configure VirtualHost

A VirtualHost is used to configure the web server to respond to queries made to our local copy of the _warmshowers.org_ website.  Arbitrarily choose the name _warmshowers.dev_ (http://warmshowers.dev) for the local copy.  

Copy the default configuration file and rename it to _warmshowers_, leaving it in the same directory:  
_sudo cp /etc/apache2/sites-available/default /etc/apache2/sites-available/warmshowers_  

Use a text editor (like _gedit_ or _vi_) to open the file _warmshowers_:  
_sudo vi /etc/apache2/sites-available/warmshowers_  

Append a block of code similar to the one below to this file.  Note that it defines the top-level Drupal directory to be /home/warmshowers.  
    \<VirtualHost *:80>  
	ServerAdmin webmaster@localhost  
	ServerName warmshowers.dev  
	DocumentRoot /home/warmshowers  
	ErrorLog ${APACHE_LOG_DIR}/error.log  
	# Possible values include: debug, info, notice, warn, error, crit,  
	# alert, emerg.  
	LogLevel warn  
	CustomLog ${APACHE_LOG_DIR}/access.log combined  
    \</VirtualHost>

Copy the _index.html_ file in this directory to _/home/warmshowers_:  
_sudo mkdir /home/warmshowers_  
_sudo cp /etc/apache2/sites-available/index.html /home/warmshowers_  

Note that _index.html_ has the code that displayed the message **It Works!** when _http://warmshowers.dev_ was typed into the browswer.  With a plain text editor, edit the _index.html_ file just copied:   
_sudo vi /home/warmshowers/index.html_  

Change the text that is displayed to something like _Warmshowers.dev is Alive_ (this file will be used to test our configuration changes shortly).   

In the file _/etc/hosts_ a single line of code needs to be added:  
	_127.0.0.1		localhost_  

Disable the old configuration file (_/etc/apache2/sites-available/default_):  
_sudo a2dissite default_  

Reload the server:  
_sudo /etc/init.d/apache2 reload_  

Enable the new configuration file (_/etc/apache2/sites-available/warmshowers_):  
_sudo a2ensite warmshowers_   

Restart the server:  
_sudo /etc/init.d/apache2 restart_

Test the two virtual hosts to verify they are functional by typing two commands into the browser:  
_http://localhost_  
The correct response displays the phrase **It Works!**  
_http://warmshowers.dev_  
The phrase **Warmshowers.dev is Alive** should appear in the browser  

### import warmshowers.org Drupal files

The Drupal files for warmshowers.org are archived on Github (at _https://github.com/rfay/Warmshowers.org_).  Put a copy of these files in the _/home/warmshowers_ directory.  

After logging into Github go to the Warmshowers.org page linked to above.  Click on the _Downloads_ button on this page.  In the popup that appears select the _.tar.gz_ format for the file.  Then choose to open the file in **Archive Manager**.  

Use **Archive Manager** to decompress, unpack, and then move the archived warmshowers.org files into the _/home/warmshowers_ directory.  

Remove the _index.html_ file that was added to _/home/warmshowers_ earlier to test our configuration:  
_sudo rm /home/warmshowers/index.html_  


### import warmshowers.org MySQL database

A database for warmshowers.org was archived on _Dropbox_ (at https://www.dropbox.com/home/warmshowers#:::54714682).  Put a copy of these files into the MySQL database created earlier.  

After logging into _Dropbox_ select the _Files_ tab.  Then click on the _warmshowers_ folder that appears in the list.  Right-click on the file _ws_sanitized_db_20110705.sql.gz_ and choose _Download File_ from the menu that appears.  In the menu that appears choose to _Save_ this file to a destination of your choice (e.g., /home/Downloads).  

The database file needs to be decompressed:  
_gzip -d ws_sanitized_db_20110705.sql.gz_  

Import the decompressed file into the MySQL database (named _mysql_) created earlier:  
_mysql -p -u root mysql < ws_sanitized_db_20110705.sql_  

