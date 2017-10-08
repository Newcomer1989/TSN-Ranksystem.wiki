**This are the requirements:**
***
![requirements](https://user-images.githubusercontent.com/18570683/30435167-65e67930-9969-11e7-99e7-d797c213ec7d.PNG)

**With these installed packages it should run smoothly on a Debian9(Stretch) system:**
***
`apt-get install mariadb-server mariadb-client`

`apt-get install apache2`

`apt-get install php7.0-zip php7.0-curl php7.0-xml php7.0-mysql php7.0-common`

`apt-get install phpmyadmin` (if needed / if you want it / Personally, I think it's a very useful tool for beginners.)
***
**If you finished with that and your using the standart webuser from debian9:**
***
download the latest release or the experimental version.

the best way to do this is to go to your webspace folder via console and download with wget http/link dsa.

then you're untar or unzip the whole thing.

Now, a new folder should be available with tsn-rank system to check with

`Is`

**if found:**

`chown www-data: www-data tsn-ranksystem/* -Rf`

now the following folders and files in the tsn-ranksystem folder need the following chmod' s

change to the folder once and then (assuming it is the stable release)

`chmod 777 icons/ avatars/ logs/ update/ other/dbconfig. php -Rf`

Now you have to create a database user in your Mariadb and of course a database that the user can access.

Once you've done that, you can go to your homepage

YourHp.de/tsn-ranksystem/install.php

Here you will be guided through, should something else be wrong or missing know that the ranksystem will point to it, if everything runs correctly you are finished after that and you can use the ranksystem.
