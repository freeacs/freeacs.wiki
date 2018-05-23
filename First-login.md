Before, everything in Freeacs was named after xAPS, the original product name.

And the default admin password was colored by this. 
The default admin password has until now up to and including freeacs-2.0.0-RC10, been "xaps". 

Now (from freeacs-2.0.0-RC11 or any other version) the default admin password is, before a user is written to the user table or added/updated in web, "freeacs".

Hovewer, the default password functionality in Freeacs Web is going to be removed in favor of property configured password, which, if missing, will disable login in Freeacs Web. Its a major security hole to allow login to a system like this when there are no users defined in the system.