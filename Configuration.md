# Configuration
You have your RaspiControl installed on your system, it's time to configure it.

## Configuration file
Configuration file is situated in _/etc/RaspiControl_ directory ant it is named _config.json_,in this file you will find all parameters that can be modified to personalize your installation.

### Basic Configuration
The first thing that you have to configure is the database settings: 
```json
"Database": {
    "DB_Host": "localhost",
    "DB_Name": "dbname",
    "DB_Username": "user",
    "DB_Password": "password"
  }
```
where you have to insert:
* Host where database is situated,
* Database Name (raspicontrol),
* Username that have permission on this database (root user is not suggested)
* Password of the user  

you can use a text editor to do this (_vi, nano_)  

### Command configurations
There are two kind of command that can be configured in this file:
* Services: command that can be executed to manage services (_start, stop, reload, etc..._)
* Actions: actions that have to be executed with root permissions (_reboot, poweroff, mount, etc..._)  

#### Services
To configure a service you need to add a line where you have to write service name (without spaces) and at most three command that can be executed.
```json
"services": {
    "vsftpd": "start|stop|reload",
    "samba": "start|stop",
    "servicename": "type1|type2|type3"
  }
```
types define ***three different command*** that application can execute, it's important to remember the action that we assign to each type because it will be useful in database configuration.

#### Actions
Actions are very similar to services but have only one type, before ':' you have to type an ***univocal*** name without spaces, after ':' you have to type the real command that have to be executed on raspberry.
```json
"actions": {
    "reboot": "reboot",
    "mount_nas": "mount /dev/sdb1 /media/nas"
  }
```
there are other options that will be explained later in the [optional configuration](https://github.com/lukdog/RaspiControl/wiki/Optional-Configuration).

## Database Configuration (_Temporary_)
I'm working to automatize this process but at the moment you have to do it manually, in fact actions and services are now configured for backend but ***not for the application***, that need scripts in database.  
To configure them, we can use _phpmyadmin_ : `# apt-get install phpmyadmin`.  

When you have installed it, you can connect to _http://raspberry_host/phpmyadmin/_ and login with raspicontrol account, then you can open CATEGORIES Table and insert some lines with category names: (_General, File Sharing, Etc..._).
When you have created some category we can move to SCRIPTS and configure commands: you have to insert lines in this way:

* NAME: name that will be visualized by users in application
* CATEGORY: name of a category inserted before
* CMD: command that have to be executed:
  * If a root command you have to insert the name (of service or action) that you have before semicolon in configuration file.
  * If a non root command you have to insert the real command that have to be executed (_Example: ping 8.8.8.8_).
* TYPE: the type inserted in configuration file, or if a non root command: ***4***
* ALERT: an alert that will be showed to users when execute this command

For Example: if i have to configure ***vsftpd*** scripts as in my example of services configuration i will insert three lines: 
 
NAME | CATEGORY | CMD | TYPE | ALERT
--- | --- | --- | --- | ---
Start FTP | File Sharing | vsftpd| 1 | Do you want to Start FTP?
Stop FTP | File Sharing |vsftpd | 2 | Do you want to Stop FTP?
Reload FTP | File Sharing | vsftpd| 3 | Do you want to reload FTP configuration?

## User configuration
When your application is configured you can use use it from your browser: _http://raspberry_host/control/_, when you connect it for the first time, app will ask you to create the first ***admin user***, than you can login and use it.