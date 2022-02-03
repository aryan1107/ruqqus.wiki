## Installing for production
The following are instructions on setting up Ruqqus server and all of it's dependencies in a way ready for production environment on Ubuntu server.

---
## Prerequisites
You will need:
- Server running Ubuntu 18.04 or Ubuntu 20.04 with at least 1GB of memory
- Python 3.7 - **IMPORTANT:** Ruqqus will not work on Python 3.8
- pip (Package installer for Python)
- Systemd
- A registered domain name



## Clone the GitHub repository
Firstly you need to fetch the Ruqqus codebase. Best way of doing this is by utilizing git, so you can always pull new changes made the the code.
Navigate to the home directory (you can choose any other directory but this will require more changes to the startup script later on):
```bash
cd ~
```
And after that clone the repository:
```bash
git clone https://github.com/ruqqus/ruqqus.git
```



## Install and configure `nginx` ([reference](https://ubuntu.com/tutorials/install-and-configure-nginx))
Run the following commands
```
sudo apt update
sudo apt install nginx
```
This will install `nginx` on the server. You can verify this by visiting your server ip in a browser.

Now might also be a good time to create DNS A-Record, from your domain, pointing to the server IP address, also SSL certificates so you can access it over https.

Now you will need to create a `nginx` config file for your website. You can use `nginx.txt` but here is a basic minimum config that should get you going:

```nginx
server {
        server_name yourdomain.com;

        client_max_body_size 64m;

        listen      80;
        listen [::]:80;
        listen      443 ssl;
        listen [::]:443 ssl;

        ssl_certificate /path/to/ssl/certificates/certificate.cert;
        ssl_certificate_key /path/to/ssl/certificates/privkey.cert;

        location / {
                proxy_set_header  Host $host;
                proxy_set_header  X-Real-IP $remote_addr;
                proxy_set_header  X-Forwarded-Proto https;
                proxy_set_header  X-Forwarded-For $remote_addr;
                proxy_set_header  X-Forwarded-Host $remote_addr;
                proxy_pass http://localhost:5000/;
        }
}
```
Make sure to update `yourdomain.com` to the your domain, and `/path/to/ssl/certificates` with actual path to ssl certificates.

Now you have to copy this file to `sites-available` folder in nginx directory:
```bash
cp nginx.txt /etc/nginx/sites-available/ruqqus.com.conf
```
After that you have to link that file to the `sites-enabled` directory. So that any changes you do to `nginx.txt` will automatically show up when you restart the Ruqqus server:
```bash
ln -s /etc/nginx/sites-available/ruqqus.com.conf /etc/nginx/sites-enabled
```
Nginx should now be set up, and when navigating to `yourdomain.com` you should see the default Nginx message.



## Install PostgreSQL ([reference](https://www.postgresql.org/download/linux/ubuntu/))
You can install PostgreSQL by running following commands:
```bash
# Create the file repository configuration:
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

# Import the repository signing key:
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

# Update the package lists:
sudo apt-get update

# Install the latest version of PostgreSQL.
# If you want a specific version, use 'postgresql-12' or similar instead of 'postgresql':
sudo apt-get -y install postgresql
```

After PostgreSQL installs you will have to import a couple of `sql` files in order for Ruqqus to work properly. This is why it's necessary to only use tagged release of Ruqqus, because sometimes `schema.sql` , file necessary to create the database, is not up to date and of you try to install ruqqus with outdated database schema, it will cause it to crash on startup.

Run the following:
```bash
#change the user to postgres
su postgres

#navigate to the correct directory
cd ~/ruqqus

#import the database schema to postgres database
psql postgres < schema.sql

#populate all the necessary database tables
psql postgres < seed-db.sql
```
After you did that you should set a password to access the database.
You can do that by running the following:
```bash
psql

\password postgres
```
Then to exit `psql`:
```bash
\q
```
After you did that you need to change user to `root`
```bash
su root
```



## Install Redis ([reference](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-18-04))
Run the following:
```bash
sudo apt update
sudo apt install redis-server
```
This will download and install Redis and its dependencies. Following this, there is one important configuration change to make in the Redis configuration file, which was generated automatically during the installation.

Open this file with your preferred text editor:

```bash
sudo nano /etc/redis/redis.conf
```

Inside the file, find the supervised directive. This directive allows you to declare an init system to manage Redis as a service, providing you with more control over its operation. The supervised directive is set to no by default. Change this to `systemd`:

```bash
supervised systemd
```

That’s the only change you need to make to the Redis configuration file at this point, so save and close it when you are finished. Then, restart the Redis service to reflect the changes you made to the configuration file:
```bash
sudo systemctl status redis
```
If it is running without any errors, this command will produce output similar to the following:
```bash
Output
● redis-server.service - Advanced key-value store
   Loaded: loaded (/lib/systemd/system/redis-server.service; enabled; vendor preset: enabled)
   Active: active (running) since Wed 2018-06-27 18:48:52 UTC; 12s ago
     Docs: http://redis.io/documentation,
           man:redis-server(1)
  Process: 2421 ExecStop=/bin/kill -s TERM $MAINPID (code=exited, status=0/SUCCESS)
  Process: 2424 ExecStart=/usr/bin/redis-server /etc/redis/redis.conf (code=exited, status=0/SUCCESS)
 Main PID: 2445 (redis-server)
    Tasks: 4 (limit: 4704)
   CGroup: /system.slice/redis-server.service
           └─2445 /usr/bin/redis-server 127.0.0.1:6379
. . .
```
Here, you can see that Redis is running and is already enabled, meaning that it is set to start up every time the server boots.



## Set up python virtual environment:
In order not to pollute your server with python packages you should set up virtual environment for ruqqus dependencies to live in. If you don't have `virtualenv` installed you can do so by running the following:
```bash
sudo apt install python3-virtualenv
```

Now that you have `virtualenv` installed you can do the following:
```bash
cd ~
python3 -m venv venv
```
This will create a `venv` folder in your home directory, this is where ruqqus' dependencies will live



## Create `env.sh`
Now you need to create script that will load all of the necessary environmental variables in order for Ruqqus to run.
Make sure you are still in your home directory:
```bash
cd ~
```
Then create `env.sh`:
```bash
nano env.sh
```
Here is content of `env.sh` with all the necessary variables for Ruqqus to boot:
```bash
export SERVER_NAME=example.com
export REDIS_URL=redis://localhost
export DATABASE_URL=postgres://postgres:database_password@localhost:5432/postgres
export DATABASE_CONNECTION_POOL_URL=postgres://postgres:database_password@localhost:5432/postgres
export MASTER_KEY=-KTVciAUQFpFh2WdJ/oiHJlxl6FvzRZp8kYzAAv3l2OA=    #change this with your own key: openssl rand -base64 32
export HCAPTCHA_SECRET=1
export CLOUDFLARE_KEY=1
export AWS_ACCESS_KEY_ID=1
export AWS_SECRET_ACCESS_KEY=1
export SESSION_COOKIE_SECURE=false
export GIPHY_KEY=1
export FLASK_DEBUG=1
export FORCE_HTTPS=0
export CLOUDFLARE_ZONE=1
export DISCORD_BOT_TOKEN=1
export WEB_CONCURRENCY=3
export WORKER_CONNECTIONS=6

```



## Install `gunicorn` ([reference](https://docs.gunicorn.org/en/stable/install.html))
Run the following:
```bash
pip install gunicorn
```
This should install `gunicorn` globally



## Install New Relic **OPTIONAL** ([reference](https://docs.newrelic.com/docs/agents/python-agent/installation/standard-python-agent-install/))
You can skip this step if you don't want to use New Relic to monitor the server performance.


Make sure you have your New Relic [license key](https://docs.newrelic.com/docs/accounts/accounts-billing/account-setup/new-relic-license-key/). (If you don't yet have a New Relic account, [sign up](https://newrelic.com/signup) to get one.)

Install the **newrelic** Python package using **pip** by running:
```bash
pip install newrelic
```
Generate the agent configuration file by running the command:
```bash
newrelic-admin generate-config YOUR_LICENSE_KEY newrelic.ini
```

**IMPORTANT**
If you did not install New Relic you will have to edit `startup.sh` in order to run Ruqqus  
Change: 
```bash
NEW_RELIC_CONFIG_FILE=newrelic.ini newrelic-admin run-program gunicorn ruqqus.__main__:app -k gevent -w $WEB_CONCURRENCY --worker-connections $WORKER_CONNECTIONS --preload --max-requests 10000 --max-requests-jitter 500 --bind 127.0.0.1:5000
```
To:
```bash
gunicorn ruqqus.__main__:app -k gevent -w $WEB_CONCURRENCY --worker-connections $WORKER_CONNECTIONS --preload --max-requests 10000 --max-requests-jitter 500 --bind 127.0.0.1:5000
```



## Run the server
If you followed this guide and did everything correctly your home directory should have the following folder structure
```bash
~/
├─ ruqqus/
├─ env.sh
├─ venv/
```

You should be able to run the server by navigating to the ruqqus folder:
```bash
cd ~/ruqqus
```
And run the server with:
```bash
source startup.sh
```

If you did everything right you should be able to see Ruqqus at https://yourdomain.com


***

If you are having trouble installing Ruqqus you can always ask for help from Ruqqus Comunity in [+Ruqqus](https://ruqqus.com/+Ruqqus) or in [Ruqqus Discord server](https://ruqqus.com/discord)