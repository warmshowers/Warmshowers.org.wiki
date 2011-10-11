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

Copy the "default" configuration file (_/etc/apache2/sites-available/default_) and rename it to _warmshowers_, leaving it in the same directory:  


