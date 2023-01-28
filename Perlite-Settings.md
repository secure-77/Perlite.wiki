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



