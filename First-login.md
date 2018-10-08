If you are using docker then you are using a newer bleeding version than normal custom deployment. 

At the moment master is currently coded to generate a unique random password for each module. 

Please check logs for web with docker logs freeacs_web_1 And find your auto generated admin password there. You might need to try to login with something first to trigger the load of the Users object which in turn generates the random password. Its lazy.

If deploying manually or with script:

The default admin password for Freeacs Web is `freeacs`