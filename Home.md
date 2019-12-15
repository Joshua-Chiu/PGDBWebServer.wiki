### Development Server Installation

Create the PGDB database
```
create databse PGDB;
```

Create user in the SQL database
```
CREATE USER 'pgadmin'@'localhost' IDENTIFIED BY '2.718281';
GRANT ALL PRIVILEGES ON PGDB.* TO 'pgadmin'@'localhost';
```

Install all python dependencies
```
pip install -r requirements.txt
```

Migrate columns to your SQL database
```
python manage.py migrate
```

Run the development server
```
python manage.py runserver
```

The output should be
```
    System check identified no issues (0 silenced).
    December 14, 2019 - 16:12:27
    Django version 2.2.7, using settings 'PGDBWebServer.settings'
    Starting development server at http://0.0.0.0:80/
    Quit the server with CONTROL-C.
```