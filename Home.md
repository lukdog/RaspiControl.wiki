# RaspiControl
RaspiControl is a **web application** written in PHP, that permits to control your _RaspberryPi_ (or others Linux System) from browsers, in particular from **smartphones**.
In order to use application for running also some command that requires root permissions, there is a **backend** written in Python that user can install (_optionally_) on machine. 

RaspiControl have some **dependencies** that have to be installed on your machine, in particular it requires _Apache2, MySql and PHP version 5_, (I'm working to add possibility to use others web-server and DBMS). Optionally (but suggested) it needs also _Python and inotify-tools_.
***


## Installation and Configuration
In order to use application you have to **install** and **configure it** in the proper way. It can be done in three simple steps:
* Download .zip file from GitHub.
* [Install Application](https://github.com/lukdog/RaspiControl/wiki/Installation) in your web root directory.
* [Configure it](https://github.com/lukdog/RaspiControl/wiki/Configuration) from configuration file.     
**Now you are ready to use it from browser**.

## Tested Environments 
I tested application on Raspbian on Raspberry Pi Version B, with Apache2, MySQL, PHP, Python and inotify-tools installed. I also tested it on a Debian PC with same environment and it worked good.
I'm working to test it also in other distribution and platforms with different environments.

OS | WEB-SERVER | DBMS | PHP | PYTHON | INOTIFY-TOOLS
--- | --- | --- | --- | --- | ---
Debian 8.2 | lighttpd 1.4 (Some problems) | MySql 5.5.46 | php 5.6.17 | 2.7.9 | 3.14
Debian 8.2 | apache2 2.4.10 | MySql 5.5.46 | php 5.6.17 | 2.7.9 | 3.14