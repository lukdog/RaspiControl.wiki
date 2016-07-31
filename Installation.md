# Installation
In this page I will explain you how to install application on your Raspberry Pi with Raspbian, with same procedure you can install it on others Linux machines.
For Non-Debian distribution commands can be different.

### Dependencies
Before start be sure to have dependencies installed and configured on your system:
* lighttpd or apache2 (I suggest lighttpd if your system is installed on Raspbian)
* mysql-server
* php5
* python
* inotify-tools  
Last two packages are optional, but if you want to use RaspiControl also to running commands that requires root permissions (for example start and stop a service or shutdown the system) in a secure way you have also to install them.

To be sure that a package is installed on your system you can run command  
`# dpkg -l | grep name`  
where name is the name of the package, or a part of it.

###### Lighttpd
lighttpd is a **very-light** web server, it is very useful if used in system like Raspberry Pi, if you decide to use it, remember to **configure it** to use php with fpm module.

## Pre-Install
If you want you can add an user that will be the owner of the application, to do that run command  
`# useradd -d /var/www/control -m raspicontrol`  
than you can extract .zip file in /var/www/control and apply permissions with command  
```
# chown raspicontrol -R /var/www/control
# chmod 400 -R /var/www/control/install
# chmod 400 -R /var/www/control/tools
```
### Database
We have to prepare database that will contains application data like users, script, authorization, etc...  
To do this we have to connect to mysql with root username  
`# mysql -u root -p`  
Now we can execute commands for create a user and a database.  
```sql
CREATE DATABASE raspicontrol;  
CREATE USER raspicontrol@localhost IDENTIFIED BY 'password';
```
You can substitute raspicontrol with other names if you want, and you must choose a strongest password.   
Now we can set permission for our database   
```sql
GRANT ALL PRIVILEGES ON raspicontrol.* TO raspicontrol@localhost;
FLUSH PRIVILEGES;
EXIT;
```  
After user and database creation we can import database dump in our new DB, to do that move in the app's directory (/var/www/control) and then execute command to import database dump
```
# mysql -u raspicontrol < install/raspicontrol.sql
```

## Installation
Now, you are ready to install RaspiControl backend and use it to control your Raspbian device. 
Move in install directory inside RaspiControl (_/var/www/rapicontrol/install_), from here you can run install script:
```
# chmod 500 install.sh
# ./install.sh -d
```
In this way you are going to install RaspiControl and the python daemon that permits you to run sudo command in a secure way.
if you want is possible also to choose what script have to install, to do this take a look to [install.sh script page](https://github.com/lukdog/RaspiControl/wiki/Install-Script).

Now you are ready to [configure it](https://github.com/lukdog/RaspiControl/wiki/Configuration) ...