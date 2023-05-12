# Install your own instance of the API on a nginx web server:

1. If not already hosting a nginx website, run in a terminal:

On Linux (Ubuntu, Debian and Mint):

```sh
sudo apt install nginx php-fpm
```

2. Configure PHP and nginx by running:

<!-- endpoints are from https://github.com/Benjamin-Loison/YouTube-operational-API/blob/dda79e7b8f76ed128085c6b3c3da43a331e0f99b/.htaccess#L4-L13 -->
```sh
sudo sed -i -e{56,57,60,63}'s/#//g' -e 's/php7.4-fpm/php-fpm/g;s/index index.html/index index.php index.html/g;65i\ \tlocation = /YouTube-operational-API/ytPrivate/keys.txt {\n\t\tdeny all;\n\t}\n;65i\ \tlocation ~ /YouTube-operational-API/noKey {\n\t\trewrite ^(.*)$ /YouTube-operational-API/noKey/index.php;\n\t}\n' /etc/nginx/sites-available/default
sudo sed -i "65i\ \trewrite ^/YouTube-operational-API/(search|videos|playlists|playlistItems|channels|community|webhooks|commentThreads|lives|liveChats)$ /YouTube-operational-API/$1.php;\n" /etc/nginx/sites-available/default
```

If you're also interested in having your own no-key endpoint (then you have to provide it YouTube Data API v3 keys), then add to `/etc/nginx/sites-available/default`:

```
    location ~ ytPrivate/keys.txt {
        deny all;
    }

    rewrite ^/noKey/ /noKey/index.php;
```

```h
sudo service nginx reload
```

3. Now that you are hosting a website, get the current working directory of your terminal into the folder that is online by using:

```sh
cd /var/www/html/
```

4. Clone this repository by using:

```sh
git clone https://github.com/Benjamin-Loison/YouTube-operational-API
```

5. Verify that your API instance is reachable by trying to access: http://localhost/YouTube-operational-API

Note that the CORS feature may be unsupported (cf [this `.htaccess` section](https://github.com/Benjamin-Loison/YouTube-operational-API/blob/dda79e7b8f76ed128085c6b3c3da43a331e0f99b/.htaccess#L15-L17)).

This tutorial is known to work on Linux Mint, verifying its compatibility with Debian and Ubuntu should be done.