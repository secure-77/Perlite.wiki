# Required Obsidian Settings
## Internal Links

You need to set `Files & Links` in the options from `New link format` to `Relative path to file`
![Link Options](https://raw.githubusercontent.com/secure-77/Perlite/main/screenshots/link.png "Link Options")

> :warning: This options only applies for new created links, so you need to fix already existing links in your files.

<br>

## Wikilinks

for internal links (like to other files or images) only Wikilinks are supported, so make sure that you have turned this option on (default)
![image](https://user-images.githubusercontent.com/31564517/226146215-b3253b35-2e4d-4711-9b03-4bc4b638e8d3.png)


<br>

## Fix already created links

You can use a [obsidian-link-converter](https://github.com/ozntel/obsidian-link-converter) for this.
After installation, change the "Converted Link Format" to "Relative Path" in the Plugin options

![image](https://user-images.githubusercontent.com/31564517/216268602-c9c6fef2-e618-4908-a815-f6d25c819851.png)

Then you can use the context menu on you markdown files and choose "All Links to Relative Path"

![image](https://user-images.githubusercontent.com/31564517/216268785-004616bc-d327-438f-8d3a-0013f53190d0.png)

Unfortunately you need to do this one time for every file with internal links

If you have a link, which points to a file in another folder, the link should look something like this

![image](https://user-images.githubusercontent.com/31564517/216269483-6e7d9378-0bbc-473c-b0e1-20109cf58d7a.png)

<br>


# Optional (Backend) Settings

There are some Perlite specific Settings which you can adjust.


Define these either in your docker-compose file or in your php fpm config file or via the source code

- define the starting point (root path/folder) of you notes via the variable `NOTES_PATH` or in the helper.php via `$rootDir`
- define the excluded folders via the environment variable `HIDE_FOLDERS` or `$hideFolders` in the helper.php (Folders and files starting with a "." (dot) are exclude by default)
- define if you want to use "simple" or markdown line breaks via `LINE_BREAKS`
- set `DISABLE_POP_HOVER` = true, if you want to disable the pop up on hover over internal links per default
- set `SHOW_TOC` = true, if you want to show the table of contents (outline) per default instead of the local graph 


Define these settings in the source code only:

- allow the use of raw html (unsafe) via `$Parsedown->setSafeMode(false);` in the content.php
- set the Starpage (Home) of perlite via `$index = 'README';` in the helper.php AND  `const homeFile = "README";` in the perlite.js 
- change the "about page" via `$about = '.about';` in the helper.php

<br>

# Perlite Frontend Settings

You can change some settings of the Perlite frontend, these settings will be stored in your local browser storage

![image](https://user-images.githubusercontent.com/31564517/215287457-b294bb82-7a6c-4ca7-b014-fd90fe6672c0.png)

![image](https://user-images.githubusercontent.com/31564517/235321965-d3d6df76-a561-44fc-bad1-410785d6ef2c.png)



