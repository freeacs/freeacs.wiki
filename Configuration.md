Default configuration for datasources in each service is defined inside the jar file like this:

```
# --- Main Database ---
main.datasource.jdbcUrl=jdbc:mysql://localhost:3306/acs
main.datasource.driverClassName=com.mysql.jdbc.Driver
main.datasource.username=acs
main.datasource.password=acs
main.datasource.maximum-pool-size=20
main.datasource.poolName=mainPool

# --- Syslog Database ---
syslog.datasource.jdbcUrl=jdbc:mysql://localhost:3306/acs
syslog.datasource.driverClassName=com.mysql.jdbc.Driver
syslog.datasource.username=acs
syslog.datasource.password=acs
syslog.datasource.maximum-pool-size=20
syslog.datasource.poolName=mainPool
```

Uncomment and change properties in application-config.properties to suit your environment.

Example for how you could set a different jdbcUrl and user/pass for the main database:

application-config.properties:
```
main.datasource.jdbcUrl=jdbc:mysql://123.4.3.3:3306/ourFreeacsDb
main.datasource.username=l33tuser
main.datasource.password=haxxorPassword
```