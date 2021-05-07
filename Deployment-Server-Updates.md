# Update the source files

### Set the directory
Change directories into /opt/PGDBWebServer by running the command

```cd /opt/PGDBWebServer```

Delete all local changes

```git checkout .```

Change branch to master
```git checkout master```

Update the files
```git fetch origin; git pull```

Install new requirements by running the following commands one at a time.
```
sudo pip3 install --upgrade pip
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py defaultGroups
python manage.py runserver 0.0.0.0:80 
```

Change database tables

```python manage.py migrate```

# Reload system processes

```
sudo systemctl daemon-reload
sudo systemctl restart gunicorn
sudo systemctl restart nginx
```