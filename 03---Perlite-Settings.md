# Required Obsidian Settings
For links to other obisidian files: 

You need to set `Files & Links` in the options from `New link format` to `Relative path to file`
![Link Options](https://raw.githubusercontent.com/secure-77/Perlite/main/screenshots/link.png "Link Options")

> :warning: You must recreate the image links to take effect, you can use a [Plugin](https://github.com/ozntel/obsidian-link-converter) for this!

# Optional (Backend) Settings

There are some Perlite specific Settings which you can adjust

Define these either in your docker-compose file or in your php fpm config file:

- define the starting point (root path/folder) of you notes via the variable `NOTES_PATH`
- define the excluded folders via the environment variable `HIDE_FOLDERS`
- define if you want to use "simple" or markdown line breaks via `LINE_BREAKS`

Define these settings in the source files:

- define the starting point (root path/folder) of you notes in the helper.php via `$rootDir`
- allow the use of raw html (unsafe) via `$Parsedown->setSafeMode(false);` in the content.php
- set the Starpage (Home) of perlite via `$index = 'README';` in the helper.php AND  `const homeFile = "README";` in the perlite.js 
- change the "about page" via `$about = '.about';` in the helper.php

# Perlite Frontend Settings

You can change some settings of the Perlite Frontend, these settings will be stored in your Browser Storage
![image](https://user-images.githubusercontent.com/31564517/215287457-b294bb82-7a6c-4ca7-b014-fd90fe6672c0.png)

![image](https://user-images.githubusercontent.com/31564517/215287370-697e024f-64a1-48aa-8fcf-ce447bfeb4ff.png)

