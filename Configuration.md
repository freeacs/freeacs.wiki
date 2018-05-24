Default configuration for datasources in each service is defined like this (for freeacs-2.0.0-RC10 or older):

application.properties:
```
# --- Main Database ---
xaps.datasource.jdbcUrl=jdbc:mysql://localhost:3306/xaps
xaps.datasource.driverClassName=com.mysql.jdbc.Driver
xaps.datasource.username=xaps
xaps.datasource.password=xaps
xaps.datasource.maximum-pool-size=20
xaps.datasource.poolName=xapsPool

# --- Syslog Database ---
syslog.datasource.jdbcUrl=jdbc:mysql://localhost:3306/xaps
syslog.datasource.driverClassName=com.mysql.jdbc.Driver
syslog.datasource.username=xaps
syslog.datasource.password=xaps
syslog.datasource.maximum-pool-size=20
syslog.datasource.poolName=syslogPool
```

If this is to be changed, one must update application-config.properties with the desired parameters to override.

Example for how you could set a different jdbcUrl and user/pass for the main database:

application-config.properties:
```
xaps.datasource.jdbcUrl=jdbc:mysql://123.4.3.3:3306/ourFreeacsDb
xaps.datasource.driverClassName=com.mysql.jdbc.Driver
xaps.datasource.username=l33tuser
xaps.datasource.password=haxxorPassword
```

for newer artifacts the xaps prefix is changed to main. And the default username and password and database is acs.