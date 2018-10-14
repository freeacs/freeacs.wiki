Freeacs has been redesigned to be more easily deployable. 

Visit the release page https://github.com/freeacs/freeacs/releases/latest to download the latest deployable binaries. 

I havent got to update all the docs yet but the url the devices need to have set for management is now `http[s]://<host>:<port>/tr069/prov` . Before it had to be `http[s]://<host>:<port>/tr069/` always with a slash at the end or something else otherwise the unit would receive a 302 redirect. No more:)

# Install script

You can download and install all the binaries with a one liner. Change into a directory, lets say /tmp, then run:

```wget https://raw.githubusercontent.com/freeacs/freeacs/master/scripts/install.sh -v -O install.sh && chmod +x install.sh && sudo ./install.sh;```

Note: if ubuntu doesnt find openjdk-8-jre-headless, add `unviverse` to /etc/apt/sources.list like so:
`deb http://security.ubuntu.com/ubuntu bionic-security main universe`
and do `sudo apt-get update`. Then rerun script

The above script is tested on Ubuntu 16.04.

To install on CentOS see [Install on CentOS](https://github.com/freeacs/freeacs/wiki/Install-on-CentOS)

# Docker compose

Even better, use **docker**, which doesnt care where you are running.

**However**, please note that by using docker you are running bleeding edge version of the stack, straight from master. You could run specific versions of docker images, but if you are using the script below, it will automatically use latest version tags of all services in docker hub.

First install docker ([link](https://docs.docker.com/install/)), then docker-compose ([link](https://docs.docker.com/compose/install/)) and then:

```wget https://raw.githubusercontent.com/freeacs/freeacs/master/scripts/docker-compose.yml && wget https://raw.githubusercontent.com/freeacs/freeacs/master/scripts/.env && docker-compose -p freeacs up -d```

If you are in different timezone than CEST or Europe/Oslo, you need to update .env file with correct timezone.

Be patient. The mysql container can take a considerable amount of time to bootup completely. Until then many services might restart and produce lots of error messages in the logs.

If you need to customize settings create a conf directory in the directory you downloaded and ran docker-compose up. Create folders inside this for ex web or tr069. In these directories you can for ex under conf/tr069 place a file called application-config.conf. Copy the default contents for application.conf found in github repo for tr069, copy it into the file mentioned above and eventually edit it. The file will only be picked up by recreating the container. 

To update docker containers (built regularly):

```docker-compose -p freeacs pull && docker-compose -p freeacs down && docker-compose -p freeacs up -d```

To start/restart docker-compose:

```docker-compose -p freeacs restart```

To start/restart specific service

```docker-compose -p freeacs restart web```

Check logs:

```docker-compose -p freeacs logs -f```

Check logs for tr069:

```docker-compose -p freeacs logs -f tr069```

# More information

For any more required information see https://github.com/freeacs/readme or check the [FAQ](https://github.com/freeacs/freeacs/wiki/FAQ)