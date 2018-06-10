Mostly the same process as with Ubuntu, but a different script and it works differently. 

NOTE! The script will remove any existing mysql server install prior. It will prompt before running.

```
wget https://raw.githubusercontent.com/freeacs/freeacs/master/scripts/install_centos.sh -v -O install_centos.sh && chmod +x install_centos.sh && sudo ./install_centos.sh;
```

The difference in this script is that the acs db user and root password is generated inside the script. These passwords will be echoed to the console when install is complete. 

Then you will have to update the ```/etc/default/freeacs-[module]``` files with the new acs db user password. And then restart with ```systemctl restart freeacs-[module]```

I havent got the time to around to add nginx into the mix, but it will come some time soon.