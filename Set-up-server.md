```bash
sudo apt-get install 
sudo apt-get update 
sudo apt-get upgrade 
sudo apt-get install mysql-server apache2 php php-zip zip unzip curl php-curl php-dom change directory (var/www/html) 
sudo git clone ... 
sudo mysql create database database_name; 
create user user_name; 
GRANT ALL PRIVILEGES ON *.* TO 'user_name'@'heguru' identify by 'heguru123'; 
to change env ( sudo cp env-example .env/sudo nano .env) to install package ... 
sudo apt-get install ext-package 
sudo apt-get install php-mbstring 
sudo apt-get install php-mysql 
cd /etc/apache2 
cd site-available/ 
sudo cp 000-default.conf heguru.conf sudo ln heguru.conf ../sites-enabled/heguru.conf 
sudo service apache2 restart 
sudo rm 000-default.conf 
sudo service apache2 restart 
cd html 
sudo chown www-data:www-data -R pj_name/ 
sudo a2enmod rewrite 
sudo service apache2 restart 
sudo apt-get install certbot python-certbot-apache 
sudo certbot -d mydomain
```