**Please refer to [here](https://github.com/brpowell/flask-example/wiki/Hosting-on-Digital-Ocean) for a more detailed description on how to set up a Digital Ocean server.**

1. Sign up, log in and create a "droplet". Once you have selected all of these options you will get an email from DO with droplet name, IP address, username, and a password
2. Use ssh to login to your droplet using `ssh root@YOURIP`
3. Follow the commands to reset your password
4. Update and install apache using `$ sudo apt-get update` and '$ sudo apt-get install apache2'
5. Type in the commands:
    `$ sudo apt-get install libapache2-mod-wsgi python-dev`
    `$ sudo a2enmod wsgi`
    `$ cd /var/www`
    `$ git clone https://github.com/yourgithub/cs373-idb.git
     $ cd cs373-idb`
6. Decide whether or not to use a virtual environment or not going forward.
7. Run `$ pip install -r requirements.txt`
8. Run `$ python app.py`
   This should allow you to access your web site on localhost http://127.0.0.1:5000/
9. Run `touch /var/www/cs373-idb/app/__init__.py`
10. Run the commands `$ sudo nano /etc/apache2/sites-available/cs373-idb` and '$ sudo nano /etc/apache2/sites-available/cs373-idb.conf'
11. Add the following code to the file to configure the virtual host changing the ServerName to your domain or cloud server's IP Address:
    ```<VirtualHost *:80>
        ServerName mywebsite.com
        ServerAdmin admin@mywebsite.com
        WSGIScriptAlias / /var/www/cs373-idb/app.wsgi
        <Directory /var/www/cs373-idb/app/>
            Order allow,deny
            Allow from all
        </Directory>
        Alias /static /var/www/cs373-idb/app/static
        <Directory /var/www/cs373-idb/app/static/>
            Order allow,deny
            Allow from all
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        LogLevel warn
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>```
12. Run the command `$ sudo a2ensite cs373-idb`
13. Run `$ cd /var/www/cs373-idb
    $ sudo nano app.wsgi `
14. Add these lines of code to the file: 
    `#!/usr/bin/python
    import sys
    import logging
    logging.basicConfig(stream=sys.stderr)
    sys.path.insert(0,"/var/www/cs373-idb/")

    from app.app import app
    app.secret_key = 'Add your secret key'
    `
15. Lastly, run the command `sudo service apache2 restart`


