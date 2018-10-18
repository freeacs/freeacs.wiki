## A small guide on how to enable SSL with a free domain.

Kudos to @penaivanalejandro for taking the time to wrap this up.

In this example we will register a domain for free on https://www.freenom.com

It is very easy to use the web page:

1. The availability of the site is verified.
2. And we can select some for free (with termination .tk, .gl or .ml to name a few).
3. Once selected the domain will ask us to link this domain to the IP where the FreeACS is (it must be a Public IP)
4. Activate the account.

Up to this point we have a domain for FreeACS (all for free) and running with http protocol.

Now for Ubuntu 16.04 we are going to execute the following:

```
$ sudo apt-get update
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository ppa:certbot/certbot
  (Press Enter)
$ sudo apt-get update
$ sudo apt-get install python-certbot-nginx
```

Finally, we will obtain the certificates that nginx will require with the following command:

`$ sudo certbot --nginx`

It will ask us for the domain that we previously created in freenom in the installer.
With this we will obtain 2 very important files that are downloaded in:

```
/etc/letsencrypt/live/{domain-name}/fullchain.pem
/etc/letsencrypt/live/{domain-name}/privkey.pem
```

Remember or save the path of these files.
For more information from other platforms:

```
CentOS / RHEL 7: https://certbot.eff.org/lets-encrypt/centosrhel7-nginx
Ubunti 16.04: https://certbot.eff.org/lets-encrypt/ubuntuxenial-nginx
```

Before continuing, we will take for granted that you already have the FreeACS installed and working correctly to be able to proceed.
NGINX

Edit the file /etc/nginx/nginx.conf
(Before editing the file I suggest copying the same file as backup)

Currently the following code is

```
events {
  worker_connections 19000;
}

http {
  server {
    listen 80;
    server_name localhost;

    # For the geeks: "A man is not dead while his name is still spoken." -Terry Pratchett
    add_header X-Clacks-Overhead "GNU Terry Pratchett";

    location / tr069 / {
      proxy_set_header X-Real-IP $ remote_addr;
      proxy_pass http: // localhost: 8085 / tr069 /;
    }
    location / web / {
      proxy_pass http: // localhost: 8081 / web /;
    }
    location / monitor / {
      proxy_pass http: // localhost: 8090 / monitor /;
    }
    location / webservice / {
      proxy_pass http: // localhost: 8088 / webservice /;
    }
    location / syslog / {
      proxy_pass http: // localhost: 8086 / syslog /;
    }
    location / core / {
      proxy_pass http: // localhost: 8083 / core /;
    }
    location / stun / {
      proxy_pass http: // localhost: 8087 / stun /;
    }
  }
}
```

We will edit it as follows:

```
events {
  worker_connections 19000;
}

http {
  server {
    listen 80;
    listen 443 ssl;
    server_name domain-name.tk www.domain-name.tk;

    ssl_certificate /etc/letsencrypt/live/{domain-name}/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/{domain-name}/privkey.pem;

    # For the geeks: "A man is not dead while his name is still spoken." -Terry Pratchett
    add_header X-Clacks-Overhead "GNU Terry Pratchett";

    location / tr069 / {
      proxy_set_header X-Real-IP $ remote_addr;
      proxy_pass http: // localhost: 8085 / tr069 /;
    }
    location / web / {
      proxy_pass http: // localhost: 8081 / web /;
    }
    location / monitor / {
      proxy_pass http: // localhost: 8090 / monitor /;
    }
    location / webservice / {
      proxy_pass http: // localhost: 8088 / webservice /;
    }
    location / syslog / {
      proxy_pass http: // localhost: 8086 / syslog /;
    }
    location / core / {
      proxy_pass http: // localhost: 8083 / core /;
    }
    location / stun / {
      proxy_pass http: // localhost: 8087 / stun /;
    }
  }
}
```

We go out and save changes.

We verify the syntax of the file with:
`$ sudo nginx -t`

if they get something like:
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

We can continue restarting nginx with the following command:

`$ sudo systemctl reload nginx`

At this point we have already enabled both http and https, in case you only want to use https, delete the line "listen 80" and leave the "listen 443".