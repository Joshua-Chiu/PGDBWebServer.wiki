# Start with a clean installation of Linux

[Start with a fresh installation of Linux.](https://github.com/Joshua-Chiu/PGDBWebServer/wiki/Setting-Up-Linux) 

# Install the Database 

Make sure you are up to date

```su; apt update; apt upgrade```

You need to enter the root password.

### Install the dependencies

```sudo apt install git python3-pip python3-dev libmariadb-dev mariadb-server postgresql-contrib nginx```

### Set the directory
Change directories into /opt by running the command

```cd /opt```

### Get the files
Clone the github repository 

```git clone https://github.com/Joshua-Chiu/PGDBWebServer```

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
GRANT ALL PRIVILEGES ON *.* TO 'pgadmin'localhost'; 
CREATE DATABASE PGDB;
```

Exit the shell with `ctrl` + `d`.

## Create the VENV

### Set the directory
Change directory

```cd /opt/PGDBWebServer```

### Create a virtual environment



# Configure NGINX and Gunicorn
