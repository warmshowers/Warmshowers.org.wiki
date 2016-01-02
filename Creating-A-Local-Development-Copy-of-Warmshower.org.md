**Mostly this wiki is superseded by [Warmshowers Development Environment Setup](https://github.com/warmshowers/Warmshowers.org/blob/site_d7/resources/development_docs/ws_development_env.md) which is maintained with the code. The below is still here for historical purposes.**

----

The goal is to create a copy of the warmshowers.org website on a PC running Linux. This procedure is specifically for Ubuntu 11.04, but it should work for nearly all Debian/Ubuntu variants, and the concepts are the same for All Linux and Windows/Mac installations.

## Summary of Steps to Perform

* Install a LAMP package
   * install Apache server
   * install MySQL database
   * install PHP
* configure an Apache VirtualHost
* create a database
* download/install the warmshowers.org Drupal code
* import the sanitized warmshowers.org database
* download and install the warmshowers.org user-created files
* modify the settings.php file 
* create Warmshowers.dev Administrator account
* enable Google Maps
* enable email (and prevent it accidentally going out)
* check the status report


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
You should get something like **It Works!**


### configure an Apache VirtualHost

A VirtualHost is used to configure the web server to respond to queries made to our local copy of the _warmshowers.org_ website.  We recommend that you use the name _warmshowers.dev_ (http://warmshowers.dev) for the local copy, but it could be hostname that is not a real internet hostname.

Copy the default configuration file and rename it to _warmshowers_, leaving it in the same directory:  
_sudo cp /etc/apache2/sites-available/default /etc/apache2/sites-available/warmshowers_  

Use a text editor (like _gedit_ or _vi_ or _nano_) to open the file _warmshowers_:  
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

In some cases, you will see an error about unrecognized virtual host and a new IP address 127.0.1.1 or similar. If so, add that address in the file /etc/hosts
127.0.1.1  warmshowers.dev

The virtual host warmshowers.dev works only after that.

### import warmshowers.org Drupal code

The drupal git repository is on Github (at _https://github.com/rfay/Warmshowers.org_).  Use git to get them.  

Preferably use git to get the codebase. Alternately, after logging into Github go to the Warmshowers.org page linked to above.  Click on the _Downloads_ button on this page.  In the popup that appears select the _.tar.gz_ format for the file.  Then choose to open the file in **Archive Manager**.  (Alternately, you may use git to check out the code; that's how the actual code will be managed in the long term if you end up contributing code changes to the site or update modules, etc.)

Use **Archive Manager** (or just the tar command on the command line) to decompress, unpack, and then move the archived warmshowers.org files into the _/home/warmshowers_ directory.  

Rename the file _.htaccess.d6_standard_ to _.htaccess_.  This is necessary to get Clean URLs working on the site.  
_sudo mv .htaccess.d6_standard .htaccess_  

Remove the _index.html_ file that was added to _/home/warmshowers_ earlier to test our configuration:  
_sudo rm /home/warmshowers/index.html_  

### create a database

You can either use the web-based phpMyAdmin GUI to create a database or do it from the command line. From the command line:
    echo "create database warmshowersDB;" | mysql -uroot -p<password>
    
or follow these instructions for the friendly phpMyAdmin tool:

The GUI **phpMyAdmin** will create a MySQL database.  To install it:  
_sudo apt-get install phpmyadmin_  

To enable **phpMyAdmin** a line of code should be added to the file _apache2.conf_.  Use a text editor like _gedit_ or _vi_ to edit this file:  
_sudo vi /etc/apache2/apache2.conf_  
Add the following line to the bottom of this file:  
_Include /etc/phpmyadmin/apache.conf_  

Type the following address into the browser to bring up **phpMyAdmin**:  
_http://warmshowers.dev/phpMyAdmin_  
You will be prompted for a username and password.  Input the username (_root_) and password (_xxxxxxxx_) you made earlier.  

On the page that appears there is a block labeled _MySQL Localhost_ where a database can be created.  Under the label _Create new database_ type in the database name (use _warmshowersDB_ for this example) and click on the _Create_ button.  

### import the sanitized warmshowers.org database

A sanitized database dump for warmshowers.org is available to those who need it. The passwords have been changed, etc. This is still a sensitive file and must be treated with respect and not copied beyond your local machine. Load the database dump into the warmshowersDB MySQL database you created above.  

After logging into _Dropbox_ select the _Files_ tab.  Then click on the _warmshowers_ folder that appears in the list.  Right-click on the file _ws_sanitized_db_20110705.sql.gz_ and choose _Download File_ from the menu that appears.  In the next menu choose to _Save_ this file to a destination of your choice (e.g., /home/Downloads).  

The database file needs to be decompressed:  
_gzip -d ws_sanitized_db_20110705.sql.gz_  

Import the decompressed file into the MySQL database (named _warmshowersDB_) created earlier:  
_mysql -p -u root warmshowersDB < ws_sanitized_db_20110705.sql_  


### import warmshowers.org user-created files  

The data files for _warmshowers.org_ were archived on _Dropbox_.  Put a copy of these files into the directory _/home/warmshowers/files_.  

After logging into _Dropbox_ maneuver to the _warmshowers_ folder as before.  Right-click on the file _ws_files.20110705.tgz_ and choose _Download File_ from the menu that appears.  In the next menu choose to open the file in **Archive Manager**.  

Use **Archive Manager** (or using tar) to decompress, unpack, and then move the archived files into the _/home/warmshowers/files_ directory.  

The permissions of the _/files_ directory (and its contents) needs to be changed because the Apache server cannot write to them as is.  Change the group to _www-data_ (_www-data_ is the group name of the server) and change the group and user category permissions to _read + write_:  
_sudo chgrp -R \<your_username>:www-data /home/warmshowers/files_  
_sudo chmod -R ug+rw /home/warmshowers/files_  
Note: in the chown command substitute your username for "your_username"  


### modify the settings.php file  

After the archived warmshowers.org Drupal files user-created files, and database are loaded, the file _settings.php_ must be created and configured to get the local copy functional.  
To create the file, copy _/sites/default/default.settings.php_ and save it as _settings.php_:  
_sudo cp /home/warmshowers/sites/default/default.settings.php /home/warmshowers/sites/default/settings.php_  

The variable $db\_url in the _settings.php_ file needs to be changed.  Using a plain-text editor like _vi_ open the file:  
_sudo vi /home/warmshowers/sites/default/settings.php_  
Find the following line in this file:  _$db_url = 'mysql://username:password@localhost/databasename';_  
Substitute the username/password for acessing MySQL plus the name of the database.  The line should become:  
_$db_url = 'mysqli://root:xxxxxxxx@localhost/warmshowersDB';_  

Typing http://warmshowers.dev into the browser should bring up the familiar _warmshowers.org_ home page.  


### take over the Warmshowers.dev Administrator account

The passwords for the users of warmshowers.org were changed when the database was archived.  To gain access in the _administrator_ role (user id 1) the database for _warmshowers.dev_ must be modified.  

Login to MySQL:  
_mysql -u root -h localhost -p_  
Enter your password (_xxxxxxxx_) when prompted  

At the _mysql_ prompt type in the name of the database:  
_use warmshowersDB_  

Assign the administrator account a Username (for this example use "admin") and Password (use "yyyyyyyy"):  
_update users set name='admin', pass=md5('yyyyyyyy') where uid=1;_  

Test the new username/password combination by trying to login to the _warmshowers.dev_ website.  
Access the website home page by typing _http://warmshowers.dev_ into the browser.  In the _User login_ block enter the _Username_ of _admin_ and the _Password_ of _yyyyyyyy_.  In the page that appears the first sentence in the _Login status_ block should read _Logged in as admin_.  

To assist in debugging efforts later turn off CSS and Javascript aggregation.  
While logged into _warmshowers.dev_ go to the _Performance_ page (/admin/settings/performance).  In the _Bandwidth Optimization_ block disable _Optimize CSS files_ and _Optimize JavaScript files_.  Click on the _Save configuration_ button to finish.


### enable Google Maps

A new Google Maps API key is required to make the map on __warmshowers.dev_ functional.  

Login to Google and then go to this page: http://code.google.com/apis/maps/signup.html  
Input the appropriate URL (http://warmshowers.dev) into the required URL field.  Then click on the _Generate API key_ button.  Copy the new key when it appears.

This new key must be input into the _Google Maps API key_ field on the _User Location Settings_ page (_/admin/settings/user_location_).  Click on the _Save Configuration_ button to complete the process.  

Test the functionality of the website map by going to the map page (_/map_) and using some of the control features.  


### enable email

Email must be active to verify that messages are sent from the website at the appropriate time.  Mail should be configured so that messages never actually leave your computer regardless of who they are addressed to.  

A mail server needs to be installed and **Postfix** was chosen to meet this need.  
_sudo apt-get install postfix_  
When prompted for the _general type of mail configuration_ select the last option listed _Local only_.  

**Mailutils** is a general purpose package for processing email that may be installed:  
_sudo apt-get install mailutils_  

Next configure email in Drupal.  After logging into the local copy of the _warmshowers.org_ website (http://warmshowers.dev) go to the _SMTP Authentication Support_ page (_/admin/settings/smtp_) and use the following settings:  
* Turn the module “On”  
* SMTP server (and backup server) = localhost  
* SMTP port = 25  
* Use encrypted protocol = No  
* SMTP Authentication block:  leave Username and Password blank  
* Email from address = wsl @warmshowers.dev  
* Email from name = Warmshowers.dev  

Enable the "Reroute Email" module at /admin/build/modules.

Configure email so that all the messages sent by the website go to my local email account.  Go to the _Reroute Email_ page (_/admin/settings/reroute_email_) and in the _Email address_ field enter your local email address (_kevin@localhost_)  
Click on the _Save configuration_ button when done.  

Email functionality can be tested by returning to the _SMTP Authentication_  page and sending a message.  In the _Send test email_ box enter your local email address (_kevin@localhost_) and then click on the _Save configuration_ button.  
Your mailbox can be checked by typing the following command:  
_mail_  
In the information that appears verify that there is a new message with the subject _Drupal test e-mail_ that was sent from the website (_Warmshowers.dev_).


### status report

As a final configuration check go to the _Status Report_ page (_/admin/reports/status_).  In the Report all of the fields listed should appear in green with the following exceptions:  
* Cron maintenance tasks:  this field should specify when Cron was last run  
* Drupal core update status:  _No update data available_  
* IP to Country/Additional data:  _Not available_  
* IP to Country/Database data:  _Out of date_  
* Performance logging APC (memory size):  _Disabled_  
* Upload progress:  _Not enabled_  


