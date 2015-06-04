
### Contact Information

[Randy](https://www.warmshowers.org/users/rfay), [Chris Russo](https://www.warmshowers.org/users/illmasterc), [Andrew Hughes-Onslow](https://www.warmshowers.org/user/61440)  and [Kosta Harlan](https://www.warmshowers.org/users/kostajh) have full access and control of the server, including ssh, sudo, and access to the vendor’s server control panel.

[Mark Martin](https://www.warmshowers.org/users/mayabikedude) and [Jack Turner](https://www.warmshowers.org/users/jackturner) know most everything about Warmshowers.org, membership, member management, policy, and who to talk to about what.

[Cyril Wendl](https://www.warmshowers.org/users/cyril.wendl) knows and manages the translators and everything about the translations.

### Server Hosting

The server is hosted at [OVH.com](https://ca.ovh.com/manager/login/). Chris and Kosta have access to the control panel and could contact OVH for help. Email notifications, though, would go to Randy so you'd have to refresh the control panel pages to get more access.

### DNS and Registrar

DNS is controlled on Randy’s Dreamhost account.
The domain registrar is currently Godaddy. On Randy’s account.

It seems that currently a problem with one of these would be complex. Randy also has both set up with 2-factor authentication.

### Server Characteristics and Setup

The server is Ubuntu 12.04LTS running nginx for webserving and Mariadb as a drop-in mysql replacement.  It uses php-fpm for serving PHP. Memcached is used for caching of Drupal cache items. 

The Drupal code for Warmshowers.org is in /var/www/warmshowers_org.

### Mail Handling

All outgoing mail is handled by postfix and delivered via SMTP to Mandrill. [Mail Handling is documented in the Mandrill page](Warmshowers-Mandrill-Mail-Handling)

Mail Handling is one of the most sensitive things we do, since a failure would look like silent betrayal of the entire membership. Please make sure you understand how mail handling works.

### Monitoring (Nagios)

We use Nagios to watch the server (http://monitor.thefays.us/nagios3/). It monitors memory, disk, SSL cert, etc. The monitoring server, though, is on AWS, and there can be network outages. If you see a "connection timed out" on a notification, don’t worry about it unless you see it doesn’t recover in 10 minutes or so.


### Backup and Restore

Backups are done using duplicity. Documentation of the basic technique (my notes) is at [evernote link](https://www.evernote.com/shard/s15/sh/cd68dbe2-db80-4479-a3a3-08419ac1ba48/fd124379a204a27e32f85523a2b0b299)

Backups are sent over to Amazon S3 in encrypted form. The key here is you can never access the backups without the private key used to create them. Randy, Chris, and Kosta have the secret key and the backup script with access to the AWS S3 bucket in Lastpass. Normally, you’d just use root on the server for access to this stuff; the exception would be if the server were completely lost/destroyed.

### Basic tasks

* Server reboot: "sudo reboot"
* Nginx restart: "sudo service nginx restart"
* PHP-fpm restart: "sudo service php-fpm restart"
* Mariadb restart: "sudo service mysql restart"
* Memcache restart/flush: "sudo service memcached restart"
* Update security packages: "sudo unattended-upgrade"