# Installation
In this page I'll explain you how to install application on your Raspberry Pi, with same procedure you can install it on others Linux machines.

### Dependencies
Before start be sure to have dependencies installed on your system:
* apache2 
* mysql-server
* php

If you want to use app also to running commands that requires root permissions (for example start and stop a service or shutdown the system) in a secure way you have also to install:
* python
* inotify-tools

To be sure that a package is installed on your system you can run command
`dpkg -l | grep name`
where name is the name of the package, or a part of it.