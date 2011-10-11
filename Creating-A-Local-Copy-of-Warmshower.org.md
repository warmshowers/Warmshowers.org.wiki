The goal is to create a copy of the warmshowers.org website on a PC running Linux (Ubuntu 11.04)  

## Summary of Steps to Perform

### * install Apache server
### * install MySQL database
### * install PHP
### * configure VirtualHost
### * import warmshowers.org Drupal files
### * import warmshowers.org MySQL database
### * import warmshowers.org data files
### * create User
### * enable Google Maps
### * enable email

### install LAMP

The first three steps can be covered by installing LAMP.  LAMP (**L**inux **A**pache **M**ySQL **P**HP) is a software bundle that provides the main components of a web server.

First tasksel must be installed (Tasksel is a tool that installs multiple related packages onto your system):  
_sudo apt-get install tasksel_

Now install LAMP  
_sudo tasksel install lamp-server_

To get the proper redirection of webpages the rewrite function in Apache2 must be enabled:  
_sudo a2enmod rewrite_

Create a username and password for MySQL.  
First login to MySQL:  
_mysql -u root -p_  
At the _mysql>_ prompt create username (root) and password (xxxxxxxx):  
_SET PASSWORD FOR 'root'@'localhost' = PASSWORD('xxxxxxxx');_






