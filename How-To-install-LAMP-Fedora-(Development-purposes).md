Welcome to the fedoralamp wiki! _by : Candra Dharma_

![](https://149366088.v2.pressablecdn.com/wp-content/uploads/2019/02/new-fedora-logo-typeface.png)


DM me on Instagram : [kcandradp](https://www.instagram.com/kcandradp/)

Follow This step to able to install LAMP stack for development purposes on Fedora Linux

1. **Disable SElinux Firewall**,
if SeLinux is enable you would not able to open project from another computer or open downloaded project.
Open file `/etc/selinux/config` with text editor,
find `SELINUX=enforcing` and change to `SELINUX=disabled` , save and exit now the firewall SElinux is disabled.

![](https://usuploads.s3.amazonaws.com/itlearn360/uploads/2018/01/Apache-HTTP-Server-logo-min.png)

2. **Install Apache**
`$ sudo dnf install httpd` 

`$ sudo systemctl enable httpd.service` 

`$ sudo systemctl start httpd.service` 

After installing apache you can enable and start the service using **systemd**.
Disable the open port to forbid another people accessing your computer from local network, edit apache configuration file
`/etc/httpd/conf/httpd.conf`, find `Listen 80` and change it into `Listen 127.0.0.1:80`, now your web server is closed and only can be accessed from your computer (local development).

if there any error on config file you can check using `$ sudo systemctl status httpd.service` to see the service is running normally/error

Open **Localhost** in the browser you should see the Fedora Apache Landing page

The root directory by default `/var/www/html`

To able write in root folder you can change user and access to the html folder `$ sudo chown -R user:user /foldername` , `$ sudo chmod -R 775 /foldername` flag -R mean apply everything in that folder item/subfolder

![](https://avatars.githubusercontent.com/u/25158?s=280&v=4)

3. Install php `$ sudo dnf install php`

`$ sudo dnf install php-cli`

`$ sudo dnf install php-mysqli`

after installing php check the php version installed on the terminal `$ php -v`

to check php is working properly create new file for example **index.php** , and insert this code 
`<?php phpinfo(); ?>`

To displaying **ERROR** message , edit file `/etc/php.ini`
find this code `display_errors = Off` to `display_errors = On`

Install **XDEBUG** _*optional_ `$ sudo dnf install php-xdebug` , xdebug extension already attached on php.ini don't need to edit the config. all you need to do is restart the service `$ sudo systemctl restart httpd.service`

![](https://d1.awsstatic.com/logos/partners/MariaDB_Logo.d8a208f0a889a8f0f0551b8391a065ea79c54f3a.png)

4. Install mariadb, Mariadb is **Preinstalled** on fedora , don't need to install

enable the service

`$ sudo systemctl enable mariadb` and start the service `$ sudo systemctl start mariadb`

root account for mysql is still lock , you must login to mariadb with **sudo** `$ sudo mysql -u root -p` with default password is root, inside mariadb with root account , run this command : 

`GRANT ALL PRIVILEGES on *.* to 'root'@'localhost' IDENTIFIED BY 'root'; FLUSH PRIVILEGES;`

after that exit mariadb , and you will able to login into mariadb _**without Sudo**_ `mysql -u root -p`

![](https://docs.lando.dev/phpmyadmin/images/phpmyadminicon.png)

4. phpMyAdmin

`$ sudo dnf install phpMyAdmin` after that restart **httpd.service**

access **localhost/phpmyadmin** user : root, password : root 

Scroll to end of page you will see this error : 

**_The phpMyAdmin configuration storage is not completely configured, some extended features have been deactivated. [Find out why]._**

How to solve this problem : 

Click the `Find out why` , and click `Create` link to generating missing phpmyadmin database
after that it will automatically generating PMAdb and phpmyadmindb, and problome Fix


Now you Apache/MariaDb/PHP ready for development 
if you need help you can comment or dm me on Instagram : [kcandradp](https://www.instagram.com/kcandradp/)
I speak English/Indonesia

Thank you ~
 