### Get started right away:

You can easily download all the services in the Freeacs stack. 
Change into a directory, lets say /tmp, then run:

```wget https://raw.githubusercontent.com/freeacs/freeacs/master/scripts/install.sh -v -O install.sh && chmod +x install.sh && ./install.sh;```

If you are running Ubuntu 16.04 (tested) and have enough ram, all six services should now be running, if everyhing went ok.

Even better, use **docker**, which doesnt care where you are running.

First install docker ([link](https://docs.docker.com/install/)), then docker-compose ([link](https://docs.docker.com/compose/install/)) and then:

```
wget https://raw.githubusercontent.com/freeacs/freeacs/master/scripts/docker-compose.yml
docker-compose up -d
```
A directory conf will popup in the directory you downloaded and ran docker-compose up. In this directory you can for ex under conf/web place a file called application-config.properties, which can contain overrides for properties within the web app. The file will be picked up by restart of the docker container(s).

To restart docker-compose:

```docker-compose restart```

To recreate all containers:

``` docker-compose up --force-recreate -d ```

Check logs:

```docker-compose logs -f```

### Introduction

Fusion Free ACS is the most complete TR-069 ACS available for free under the MIT License. You can download and install it, or contribute to the project!
### The shortest possible introduction
I know you are busy - therefore I shall make this as short as possible: Fusion Free ACS is a TR-069-enabled device (think of home routers and analogue phone adapters) management system. It can provision firmware and configuration, run scripts and take out reports, collect error messages and backup configuration, provide advanced search for devices and a simple dashboard for them. The system can even support HTTP/TFTP/Telnet-provisioning. The system has competed with ACSs from Axiros, Friendly and AVsystem and are comparable to those. If you want a free-of-charge system or if you want to adapt a system to suit your needs, without paying for things you do not need, then Fusion FreeACS is for you.
### A picture is worth a thousand words
[[https://github.com/freeacs/readme/blob/master/fusion-overview.png|alt=overview]]

(editors note: this history document is copied from freeacs.com and the text is written by the original maintainer @mortensimon)