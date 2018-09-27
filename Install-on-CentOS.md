# Currrently not supported
### Building rpm files is not supported on all distros. Currently working on modifying the install script for centos to convert deb files to rpm via alien. But until that is done, script and instructions below will not work.

Mostly the same process as with Ubuntu, but a different script and it works differently. 

NOTE! The script will remove any existing mysql server install prior. It will prompt before running.

```wget https://raw.githubusercontent.com/freeacs/freeacs/master/scripts/install_centos.sh -v -O install_centos.sh && chmod +x install_centos.sh && sudo ./install_centos.sh;```

The difference in this script is that the acs db user and root password is generated inside the script. These passwords will be replaced directly with sed into the ```/etc/default/freeacs-[module]``` files.

After installation access for ex web module with http://localhost/web