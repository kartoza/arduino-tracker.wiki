Expected outcome

I'm trying to make a surveillance camm with kerberos software and raspberry pi

Installation
1.To install the application (refered to as machinery)
git clone https://github.com/kerberos-io/machinery kerberos-io
cd kerberos-io
mkdir build && cd build && cmake .. && make && make check

2.To set up the webserver component I followed these instructions
sudo apt-get install php5
Installation

First make sure you've enabled following php extensions: mcrypt, phar, gd and openssl.

nano /etc/php5/cli/php.ini

uncomment extension=mcrypt.so
uncomment extension=phar.so
uncomment extension=gd.so
uncomment extension=openssl.so

Go to your www directory, the directory to which your webserver is pointing

cd /some/directory/www

Get the source code from github

git clone https://github.com/kerberos-io/web kerberos-web

Install php packages by using composer

cd kerberos-web
composer install

Change config file: edit the "configFile" variable, link it to the config directory of the kerberos-io repository. If you don't have the kerberos-io repository installed on that specific server, you can make it an empty string. In this case the option "settings" won't show up in the navigation menu.

nano app/config/app.php

Change write permission on the storage directory

chmod -R 777 app/storage

Install bower globally by using node package manager, this is installed when installing nodejs.

npm -g install bower

Install Front end dependencies with bower

cd public
bower --allow-root install

How to access

You can access the webinterface by entering the ip address in your favorite browser. You will see a login page showing up, on which you will need to enter your credentials. The default username and password is root. You are able to change this password by editing the app/config/app.php file.
What I also tried (but did not work/ was abandoned)

Installed this configured that...

Also look at (References)