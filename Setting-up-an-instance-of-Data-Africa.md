# Setting up a new instance

This guide assumes the use of Ubuntu 16.04 (LTS). Minimum suggested VM requirements are 1 vCPU, 3GB RAM and 50GB of disk space.

## Installing Software

Instal Node v7:

```bash
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Install Postgres 9.6+

```bash
sudo add-apt-repository "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main"
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install postgresql-9.6
```

Install nginx

```bash
sudo apt-get install nginx
```

## Postgres Setup

### Switch to postgres user
```sudo -u postgres```

### Create database
```createdb data_africa```

Enter a Postgres command line:
```psql```

Run the following commands:

```CREATE EXTENSION postgis;```
```CREATE EXTENSION fuzzystrmatch;```

Latest database archive is [available here](https://drive.google.com/open?id=0B0fngGlnqNt7SENoOU1tQ2pwQTA). Download the archive and unzip. Import to Postgres:


```unzip data_africa-05-03-17.sql.zip```

```bash
psql data_africa < data_africa-05-03-17.sql
```

# Setup API
Follow the [API Installation Steps](https://github.com/Datawheel/data-africa-api) to setup the API application. Ensure you are able to run the API. 

# Setup Site
Follow the [steps here](https://github.com/Datawheel/data-africa-site) to setup the Frontend Site Application

### nginx

Example nginx config for the front-end site and API (requires SSL certificate and key).

```bash
server {
    listen 80;
    listen [::]:80;
    server_name dataafrica.io;
    return 301 https://beta.dataafrica.io$request_uri;
}

server {
        listen     443 ssl;
        ssl_certificate         /path/to/fullchain.pem;
        ssl_certificate_key     /path/to/privkey.pem;

        root /var/www/html;
        #try_files /maintenance.html $uri $uri/index.html $uri.html @proxy;


        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name beta.dataafrica.io;

        location / {
                if ($request_method = 'GET') {
                        add_header 'Access-Control-Allow-Origin' '*';
                        add_header 'Access-Control-Allow-Credentials' 'true';
                        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
                        add_header 'Access-Control-Allow-Headers' 'DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type';
                }
                proxy_pass http://localhost:3300;
                proxy_set_header       Host $host;
                proxy_connect_timeout 300;
                proxy_read_timeout    120;
                proxy_send_timeout    120;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
      }
}

server {
        listen     80;
	server_name api.dataafrica.io;
        listen     443 ssl;
        ssl_certificate         /path/to/cert.pem;
        ssl_certificate_key     /path/to/sslkey.pem;


	location / {
		if ($request_method = 'GET') {
			add_header 'Access-Control-Allow-Origin' '*';
			add_header 'Access-Control-Allow-Credentials' 'true';
			add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
			add_header 'Access-Control-Allow-Headers' 'DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type';
		}

		proxy_pass http://localhost:5000;
		proxy_set_header       Host $host;
		proxy_connect_timeout 300;
		proxy_read_timeout    120;
		proxy_send_timeout    120;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header X-Forwarded-Proto $scheme;
     }
}
```

## Process manager configuration

Example systemd configuration for managing the site and API processes. Note these files will need to be customized according to the configuration. In particular paths to the underlying source code folders and Envs folder (assuming virtual environment directories are used) must be updated.

Store the following in /etc/systemd/system/data-africa-api.service:
```
[Unit]
Description = Data Africa API Service
[Service]
WorkingDirectory = /path/to/data-africa-api
ExecStart = /path/to/Envs/data-africa-api/bin/gunicorn -w 4 data_africa:app -b 127.0.0.1:5000 --timeout 120
Environment=DATA_AFRICA_DB_NAME=data_africa
Environment=DATA_AFRICA_DB_USER=postgres
Environment=DATA_AFRICA_DB_PW=YOURPASSWORDGOESHERE
Environment=DATA_AFRICA_DB_HOST=127.0.0.1
Environment=DATA_AFRICA_PRODUCTION=True
Environment=PATH=/path/to/Envs/data-africa-api/bin/
```

Store the following in /etc/systemd/system/data-africa-site.service:
```
[Unit]
Description = Data Africa Site Service
[Service]
WorkingDirectory = /path/to/data-africa-site
ExecStart = /usr/bin/npm start
```

