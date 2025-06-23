# Setup
Put the content of the [perlite directory](https://github.com/secure-77/Perlite/tree/main/perlite) from the latest release in your web root directory, your notes folder should resident as a subfolder of perlite. 

Example:

/var/www/#

└── html\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── content.php\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── MyNotes      <-- your Notes Folder\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── favicon.ico\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── helper.php\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── index.php\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── perlite.svg\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── settings.php\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── vendor



## Define your Notes Folder in Perlite
You need to define your vault (folder) name in perlite, you can do this via 1. a php environment variable or by 2. using the settings.php.

**Option 1** Add this variable to your fpm config, usually located at `/etc/php/8.4/fpm/pool.d/www.conf`. Make sure to restart you php-fpm service after adding this.

```bash
env[NOTES_PATH] = MyNotes
```

**Option 2**
Adjust the settings.php

```php
$rootDir = "MyNotes";
```

## Adjust the Nginx Config

Starting with version 1.6, Perlite uses pretty URLs. The old ?link= syntax is still supported, but is no longer passed on to the frontend. To make direct links work in Perlite, you need to make some changes in the web server configuration. You can use this configuration as an example: [perlite.conf](https://github.com/secure-77/Perlite/blob/main/web/config/perlite.conf). This also contains some security settings to prevent direct access to markdown or metadata files such as metadata.json.


The most important setting is the following:
```conf
    location / {
        try_files $uri $uri/ /index.php;
    }
```
this redirects any (file not found) path call to the index.php, which will translate the called path and retrieve the content of the file.
If you are using **Apache** as Webserver, please take a look at this issue [Hosting on Apache 2.4](https://github.com/secure-77/Perlite/issues/155).
You can also force the redirect via a [.htaccess file](https://github.com/secure-77/Perlite/issues/161).


if Perlite **is not** in the webroot directory, for example your URL is something like this `https://myserver.com/perlite` you need to adjust the config to the following and also define the path in the settings.php and perlite.js:

perlite.conf
```conf
    location /perlite {
        try_files $uri $uri/ /perlite/index.php;
    }
```

settings.php
```php
$uriPath = "/perlite/";
```

.js/perlite.js
```js
var uriPath = '/perlite/'
```

## Obsidian Requirements

follow the [Required Obsidian Settings](https://github.com/secure-77/Perlite/wiki/03---Perlite-Settings#required-settings) to get your links and images working in perlite.

## Graph Requirements

follow the [Graph Setup](https://github.com/secure-77/Perlite/wiki/Graph) to get the graph working in perlite.


<br>


## Server Requirements

- NGINX or Apache
- PHP 7.4 or 8.X

also make sure you have installed the necessary PHP modules **yaml_parse** for the metadata (apt install php-yaml)


<br>

you can also follow this tutorial for a step by step solution: https://blog.nihilism.network/selfhosting/perlite/index.html but keep in mind that you need to adjust the webserver config to the above mentioned settings.

