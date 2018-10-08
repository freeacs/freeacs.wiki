If you are using docker then you are using a newer bleeding version than normal custom deployment. 

At the moment master is currently coded to generate a uniquen random password for each module. 

Please check logs for web with docker logs freeacs_web_1 And find your auto generated admin password there. 

If deploying manually:

The default admin password for Freeacs Web is ```freeacs```.

The default password functionality in Freeacs Web is however going to be removed in favor of property configured password, which, if missing, will disable login in Freeacs Web. Its a major security hole to allow login to a system like this when there are no users defined in the system.