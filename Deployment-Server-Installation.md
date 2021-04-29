# Start with a clean installation of Linux

[Start with a fresh installation of Linux.](https://github.com/Joshua-Chiu/PGDBWebServer/wiki/Setting-Up-Linux) 

# Install the Database 

Make sure you are up to date

```su; apt update; apt upgrade```

You need to enter the root password.

### Install the dependencies

```sudo apt install vim git python3-pip python3-dev libmariadb-dev mariadb-server net-tools```

Note: You may need to install sudo with `apt install sudo`.

### Set the directory
Change directories into /opt by running the command

```cd /opt```

### Get the files
Clone the github repository 

```git clone https://github.com/Joshua-Chiu/PGDBWebServer```

Get the client_secret files. You will need access to the PGDB web configuration

Check if you have access by logging into github and checking this [link](https://github.com/pgdb/ServerConfig/invitations)

```git submodule update --init --recursive```

Enter your github username and password if necessary

### Set the directory
Change directories into /opt/PGDBWebServer by running the command

```cd /opt/PGDBWebServer```

## Setup MariaDB

```mysql_secure_installation```

 - Leave first the password field blank
 - Set root password? Y
 - Remove anonymous users? Y
 - Disallow root login remotely? Y
 - Remove test database and access to it? Y
 - Reload privilege table now? Y

Login tio the SQL shell

```mysql -u root -p```

Enter the root password

```
CREATE USER 'pgadmin'@'localhost' IDENTIFIED BY '2.71828'; 
GRANT ALL PRIVILEGES ON *.* TO 'pgadmin'@'localhost'; 
CREATE DATABASE PGDB;
```

Exit the shell with `ctrl` + `d`.

## Create the VENV

## Create a virtual environment

### Set the directory
Change directory

```cd /opt/PGDBWebServer```

### Setup the interpreter

Run the following commands one at a time.
```
sudo pip3 install --upgrade pip
sudo pip3 install virtualenv
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py defaultGroups
python manage.py runserver 0.0.0.0:80 
```

Checkpoint: Check to make sure that everything is working so far by going to the ip address (`hostname -I`) of the server in a web browser on another machine. 

Terminate the Server with `ctrl` + `c`.

Checkpoint: Check gunicorn's ability to bind the project by running `gunicorn --bind 0.0.0.0:8000 PGDBWebServer.wsgi`

Terminate gunicorn with `ctrl` + `c`.

### Deactivate the Virtual Environment

Run `deactivate`

# Configure NGINX and Gunicorn

`sudo apt install nginx`

### Setup the Socket File
`sudo vim /etc/systemd/system/gunicorn.socket`

Press the `i` key to go into insert mode and paste in the following

```
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock

[Install]
WantedBy=sockets.target
```

Press the `esc` key to exit insert mode.
Press the `:` then the `w` then the `q` key.

### Setup the Service File
`sudo vim /etc/systemd/system/gunicorn.service`

Press the `i` key to go into insert mode and paste in the following

```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=pgdb
Group=www-data
WorkingDirectory=/opt/PGDBWebServer
ExecStart=/opt/PGDBWebServer/venv/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/run/gunicorn.sock \
          PGDBWebServer.wsgi:application

[Install]
WantedBy=multi-user.target
```

Ensure the line `User=pgdb` is replaced with the correct user in your setup

Press the `esc` key to exit insert mode.
Press the `:` then the `w` then the `q` key.

### Enable the System Service

```
sudo systemctl start gunicorn.socket
sudo systemctl enable gunicorn.socket
```

Check the status of the process to find out whether it was able to start:

`sudo systemctl status gunicorn.socket`

Next, check for the existence of the gunicorn.sock file within the /run directory:

`file /run/gunicorn.sock`

Output should be

`/run/gunicorn.sock: socket`


If the systemctl status command indicated that an error occurred or if you do not find the gunicorn.sock file in the directory, it’s an indication that the Gunicorn socket was not able to be created correctly. Check the Gunicorn socket’s logs by typing:

`sudo journalctl -u gunicorn.socket`

Take another look at your `/etc/systemd/system/gunicorn.socket` file to fix any problems before continuing.

### Reload all the processes

```
sudo systemctl daemon-reload
sudo systemctl restart gunicorn
```

## Configure Nginx to Proxy Pass to Gunicorn

### Setup the Sites File
`sudo vim /etc/nginx/sites-available/PGDBWebServer`

Press the `i` key to go into insert mode and paste in the following

```
server {
    listen 80;
    server_name _;

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /etc/PGDBWebServer;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/run/gunicorn.sock;
    }
}
```

Press the `esc` key to exit insert mode.
Press the `:` then the `w` then the `q` key.

### Symlink the file

`sudo ln -s /etc/nginx/sites-available/PGDBWebServer /etc/nginx/sites-enabled`

### Test your Nginx configuration for syntax errors by typing:

`sudo nginx -t`

### Restart NGINX

Change directories by running `cd /etc/nginx/sites-enabled`

Remove the default site: `rm default`

Restart the service

`sudo systemctl restart nginx`

# Setup the Uncomplicated Firewall

```
apt install ufw
systemctl enable ufw
ufw delete allow 8000
ufw allow 'Nginx Full'
```

Ensure that the firewall does not interfere with the normal operation of the database. This can be checked by access the site by the specific ip address.

# Setup DDclient

Setup `ddclient` to resolve a domain to this device. Start by installing with `apt install ddclient`

Select Other as the ddns provider
![image](https://user-images.githubusercontent.com/32609753/116193024-8db26d80-a6e3-11eb-9caf-7ca809cee34d.png)

The current service that is used for ddns is `api.dynu.com`
![image](https://user-images.githubusercontent.com/32609753/116193938-00701880-a6e5-11eb-887b-497322be7767.png)

Which uses the dyndns2 protocol 
![image](https://user-images.githubusercontent.com/32609753/116193980-0c5bda80-a6e5-11eb-85d4-258b352a1ec0.png)

Enter the username and password for the service. 
![image](https://user-images.githubusercontent.com/32609753/116194012-1aa9f680-a6e5-11eb-8ac3-d1749abcdef4.png)

The service that should be updated is `eth0` as that is the address within the local LAN network
![image](https://user-images.githubusercontent.com/32609753/116194173-547afd00-a6e5-11eb-89c7-148a74133946.png)

Enter the domain name
![image](https://user-images.githubusercontent.com/32609753/116194222-665ca000-a6e5-11eb-8aee-14853975cd4d.png)

This setup should now be completed. Run 

`ddclient -daemon=0 -debug -verbose -noquiet`

and confirm the last lines of the output is similar to the following

```
DEBUG:    get_ip: using if, eth0 reports XXX.XXX.XXX.XXX
SUCCESS:  domain.freeddns.org: skipped: IP address was already set to XXX.XXX.XXX.XXX.
```

If it reports undefined: run the command `sudo ifconfig`.

Identify the block that contains the local ip address (192.168.X.X or 10.32.XXX.XXX).

```
eno1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet **IP_ADDRESS**  netmask 255.255.240.0  broadcast 10.32.207.255
        inet6 fe80::fab1:56ff:febd:be0d  prefixlen 64  scopeid 0x20<link>
        ether f8:b1:56:bd:be:0d  txqueuelen 1000  (Ethernet)
        RX packets 607232  bytes 358981988 (342.3 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 24401  bytes 2900339 (2.7 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 20  memory 0xf7c00000-f7c20000 
```

Notice that the block starts with `eno1`.

Open the ddclient config with `vim /etc/ddclient.conf`.

Press the `i` key to enter insert mode

Change the line that reads `use=if, if=eth0` to `use=if, if=eno1`, or whatever the identified interface was.


Press the `esc` key to exit insert mode.
Press the `:` then the `w` then the `q` key.

Run `ddclient -daemon=0 -debug -verbose -noquiet`


When it reports success, run the service as a daemon with `/usr/sbin/ddclient -daemon 300 -syslog`.



Go to another computer on the network and enter the domain. It should welcome you to the login page. 








