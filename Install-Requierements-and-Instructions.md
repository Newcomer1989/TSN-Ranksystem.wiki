***
**This are the requirements:**
***
![requirements](https://user-images.githubusercontent.com/18570683/30435167-65e67930-9969-11e7-99e7-d797c213ec7d.PNG)
***
**With these installed packages it should run smoothly on a Debian9(Stretch) system:**
***
`apt-get install mariadb-server mariadb-client`

`apt-get install apache2`

`apt-get install php7.2-zip libapache2-mod-php7.2 php7.2-curl php7.2-xml php7.2-mysql php7.2-common php7.2-ssh2`

`apt-get install phpmyadmin` (if needed / if you want it / Personally, I think it's a very useful tool for beginners.)

***
**If you finished with that and you're using the standart webuser from debian9:**
***
download the latest release or the experimental version.

the best way to do this: 

Go to your webspace folder via ssh console

Webspace folder is mostly:

`/var/www/html`
or
`/var/www`

then download it with wget http/link.de .

then you're untar or unzip the whole thing.

Now, a new folder should be available with tsn-ranksystem, you can check it with

`Is`

**if found:**

`chown www-data:www-data tsn-ranksystem/* -Rf` <- on lamp / "apache" and may also "nginx" server's most time this is the standart webuser and should be set, if not the cronjob later may not work correctly.

Now the following folders and files in the tsn-ranksystem folder need the following chmod' s

change to the folder once and then (assuming it is the stable release)

`chmod 777 tsicons/ avatars/ logs/ update/ other/dbconfig. php -Rf`

Now you have to create a database user in your Mariadb and of course a database that the user can access.

Once you've done that, you can go to your homepage

YourHp.de/tsn-ranksystem/install.php

Here you will be guided through, should something else be wrong or missing know that the ranksystem will point to it, if everything runs correctly you are finished after that and you can use the ranksystem.
***
**Hints:**
***

A cronjob is good for keep the bot alive:

`*/10 * * * * sudo -u www-data php /path/to/your/ranksystem/worker.php check >/dev/null 2>&1`