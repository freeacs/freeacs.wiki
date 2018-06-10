Freeacs has been redesigned to be more easily deployable. 

Visit the release page https://github.com/freeacs/freeacs/releases/latest to download the latest deployable binaries. 

# Install script

You can download and install all the binaries with a one liner. Change into a directory, lets say /tmp, then run:

```wget https://raw.githubusercontent.com/freeacs/freeacs/master/scripts/install.sh -v -O install.sh && chmod +x install.sh && sudo ./install.sh;```

The above script is tested on Ubuntu 16.04.

To install on CentOS see [https://github.com/freeacs/freeacs/wiki/Installation-of-FreeACS-on-CentOS](https://github.com/freeacs/freeacs/wiki/Installation-of-FreeACS-on-CentOS)

# Docker compose

Even better, use **docker**, which doesnt care where you are running.

First install docker ([link](https://docs.docker.com/install/)), then docker-compose ([link](https://docs.docker.com/compose/install/)) and then:

```
wget https://raw.githubusercontent.com/freeacs/freeacs/master/scripts/docker-compose.yml
docker-compose -p freeacs up -d
```
A directory conf will popup in the directory you downloaded and ran docker-compose up. In this directory you can for ex under conf/web place a file called application-config.properties, which can contain overrides for properties within the web app. The file will be picked up by restart of the docker container(s).

To start/restart docker-compose:

```docker-compose restart```

To recreate and start all containers:

``` docker-compose up --force-recreate -d ```

Check logs:

```docker-compose logs -f```

# More information

For any more required information see https://github.com/freeacs/readme or check the [FAQ](https://github.com/freeacs/freeacs/wiki/FAQ)