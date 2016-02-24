# Installation
In this page I'll explain you how to install application on your Raspberry Pi with Raspbian, with same procedure you can install it on others Linux machines.
For Non-Debian distribution commands can be different.

### Dependencies
Before start be sure to have dependencies installed and configured on your system:
* apache2 
* mysql-server
* php

If you want to use RaspiControl also to running commands that requires root permissions (for example start and stop a service or shutdown the system) in a secure way you have also to install:
* python
* inotify-tools

To be sure that a package is installed on your system you can run command  
`# dpkg -l | grep name`  
where name is the name of the package, or a part of it.

## Pre-Install
If you want you can add an user that will be the owner of the application, to do that run command  
`# useradd -d /var/www/control -m raspicontrol`  
than you can extract .zip file in /var/www/control and apply permissions with command  
`# chown raspicontrol -R /var/www/control`
### Database
We have to prepare database that will contains application data like users, script, authorization, etc...  
To do this we have to connect to mysql with root username  
`# mysql -u root -p`  
Now we can execute commands for create a user and a database
`CREATE DATABASE raspicontrol;
 CREATE USER raspicontrol@localhost IDENTIFIED BY 'password';` 