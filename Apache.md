Setting up a VM to host Potree requires Apache

[Setting up Apache on Linux](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Set_up_a_basic_working_environment)

```
sudo apt-get update
sudo apt-get install apache2
```

open `/etc/apache2/sites-available/000-default.conf` and edit the line 'DocumentRoot /var/www/html' to read ' DocumentRoot /home/username/htdocs'

```
sudo nano /etc/apache2/sites-available/000-default.conf
```

below 'DocumentRoot /var/www/html' add:

```
<Directory />
                Options FollowSymLinks
                AllowOverride None
                Require all denied
        </Directory>
        <Directory /home/USERNAME/htdocs/>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride None
                Require all granted
        </Directory>
```

Restart Apache

```
sudo apachectl restart
```