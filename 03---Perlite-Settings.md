# Required Obsidian Settings
## Internal Links

You need to set `Files & Links` in the options from `Shortest path when possible` to `Relative path to file` 
![Link Options](https://raw.githubusercontent.com/secure-77/Perlite/main/screenshots/link.png "Link Options")

`Absolute path to file` is also supported but need to be set in the Perlite Settings, check the ABSOLUTE_PATHES setting.

> :warning: Obsidian should update your links in the vault automatic after the change however, in any case this wont work you can fix this manually (check the FAQs)

> Obsidian can automatically update internal links in your vault when you rename a file. If you want to be prompted instead, you can disable it under Settings → Files & Links → Automatically update internal links.

<br>

## Wikilinks

for internal links (like to other files or images) only Wikilinks are supported, so make sure that you have turned this option on (default)
![image](https://user-images.githubusercontent.com/31564517/226146215-b3253b35-2e4d-4711-9b03-4bc4b638e8d3.png)

<br>

# Optional Perlite Settings

There are some Perlite specific settings which you can adjust.
Define these either in your docker-compose file or in your php fpm config file

## NOTES_PATH
set `NOTES_PATH=Demo`, to define the obsidian vault folder (root path/folder) of you notes, the folder need be a subfolder of Perlite/perlite

## HIDE_FOLDERS
set `HIDE_FOLDERS=docs,private,trash`, to exclude (array of) folders to be visible in the left side nav panel. Folders and files starting with a "." (dot) are exclude by default.

## LINE_BREAKS
set `LINE_BREAKS=true`, if you want to use "simple" line breaks instead of markdown line breaks

## ALLOWED_FILE_LINK_TYPES
set `ALLOWED_FILE_LINK_TYPES=pdf,doc`, (array of) file types you want to allow to be displayed as a direct link in your notes.

## ABSOLUTE_PATHES
set `ABSOLUTE_PATHES=true`, to use absolute file paths instead of relative paths for internal links.

## DISABLE_POP_HOVER
set `DISABLE_POP_HOVER=true`, to set the default behavior of the pop up on hover over internal links

## SHOW_TOC
set `SHOW_TOC=true`, if you want to show the table of contents (outline) per default instead of the local graph 

## HOME_FILE
set `HOME_FILE=README`, if you want to set your home page to README.md in the vault root directory. This must be a .md file, so you need to define the filename only (without the extension)

## FONT_SIZE
set `FONT_SIZE=15`, to set the default font size

## HTML_SAFE_MODE
set `HTML_SAFE_MODE=false`, to allow html in your markdown

## TEMP_PATH
set `TEMP_PATH=/tmp`, to define the location where the graph temp file will be stored

## Social Media Settings
set these settings for Social Media Meta Tags

- SITE_TITLE=Demo
- SITE_TYPE=article
- SITE_URL=
- SITE_IMAGE=
- SITE_DESC=
- SITE_NAME=
- SITE_TWITTER=


<br>

# Perlite Frontend Settings

You can change some settings of the Perlite frontend, these settings will be stored per user in the local browser storage

![image](https://user-images.githubusercontent.com/31564517/215287457-b294bb82-7a6c-4ca7-b014-fd90fe6672c0.png)

![image](https://user-images.githubusercontent.com/31564517/235321965-d3d6df76-a561-44fc-bad1-410785d6ef2c.png)



