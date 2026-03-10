# Required Obsidian Settings
## Internal Links

You need to set `Files & Links` in the options from `Shortest path when possible` to `Relative path to file` 
![Link Options](https://raw.githubusercontent.com/secure-77/Perlite/main/screenshots/link.png "Link Options")


`Absolute path to file` is also supported but need to be set in the Perlite Settings, check the ABSOLUTE_PATHES setting.

> :warning: This options only applies for new created links, so you need to fix already existing links in your files.
> Obsidian can automatically update internal links in your vault when you rename or move a file. 

### Fix already created links
You can use the [obsidian-link-converter plugin](https://github.com/ozntel/obsidian-link-converter) for this.
After installation, change the "Converted Link Format" to "Relative Path" or  "Absolute Path" in the Plugin options

![image](https://user-images.githubusercontent.com/31564517/216268602-c9c6fef2-e618-4908-a815-f6d25c819851.png)

Then go to the command palette and search for `vault:` and select convert all "Links to Markdown". Confirm the Messagebox and do the same again but this time select "Links to Wiki", this way you can force the plugin to update all your links to the correct format.

![image](https://github.com/secure-77/Perlite/assets/31564517/ce920dee-43c1-4e45-ad20-b6de67f09a6f)

If you only want to convert Links in specific files you can use the context menu on you markdown file and choose "All Links to Relative Path | Absolute Path"

![image](https://user-images.githubusercontent.com/31564517/216268785-004616bc-d327-438f-8d3a-0013f53190d0.png)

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

## URI_PATH
set `URI_PATH=/`, change this only if Perlite is not hosted or accessible via the root path.

## HIDE_FOLDERS
set `HIDE_FOLDERS=docs,private,trash`, to exclude (array of) folders to be visible in the left side nav panel. Folders and files starting with a "." (dot) are exclude by default.

## HIDDEN_FILE_ACCESS
set `HIDDEN_FILE_ACCESS=true`, if you want to allow access to markdown files stored in `HIDE_FOLDERS`. Keep in mind that even when this variable is set to false, direct access to any file in this folder must also be denied by the rules of your web server.

## NICE_LINKS
set `NICE_LINKS=true`, the show the filename only without the path for internal links.

## HIGHLIGHTJS_LANGS
set `HIGHLIGHTJS_LANGS=powershell,x86asm`, (array of) to add additional [highlightjs languages](https://highlightjs.readthedocs.io/en/latest/supported-languages.html).

## LINE_BREAKS
set `LINE_BREAKS=true`, if you want to use "simple" line breaks instead of markdown line breaks.

## ALLOWED_FILE_LINK_TYPES
set `ALLOWED_FILE_LINK_TYPES=pdf,doc`, (array of) file types you want to allow to be displayed as a direct link in your notes.

## ABSOLUTE_PATHS
set `ABSOLUTE_PATHS=true`, to use absolute file paths instead of relative paths for internal links.

## DISABLE_POP_HOVER
set `DISABLE_POP_HOVER=true`, to set the default behavior of the pop up on hover over internal links

## SHOW_TOC
set `SHOW_TOC=true`, if you want to show the table of contents (outline) per default instead of the local graph

## SHOW_LOCAL_GRAPH
set `SHOW_LOCAL_GRAPH=false`, if you want to disable the local graph.

## ZETTELKASTEN_FILENAMES_ENABLED
set `ZETTELKASTEN_FILENAMES_ENABLED=true`, enable ZETTELKASTEN formatted filenames. Be aware that this setting has a huge performance impact to the app and your server I/O. Every time the menu is loaded (which happens with every request) ALL files are reread to obtain the title / headline.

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

## Custom Site Settings

![image](https://github.com/secure-77/Perlite/assets/31564517/af88b050-8faf-45f0-bd7c-190a732c2980)

To enable the custom site view in the top left corner, you need to set a `SITE_LOGO`. For example `SITE_LOGO=logo.svg`. When you set a png or jpg, the logo will be rounded (you can change this in the perlite.css). You need to set a relative path to you logo from the perlite folder (where the helper.php is stored)

- The website description below the logo will be used from `SITE_DESC`
- The link to X will be used from `SITE_TWITTER`.
- For a Github link you can set `SITE_GITHUB`
- For a custom Website link (the flag icon) you can set `SITE_HOMEPAGE`. If not set, the the `SITE_URL` will be used.



<br>

# Perlite Frontend Settings

You can change some settings of the Perlite frontend, these settings will be stored per user in the local browser storage

![image](https://user-images.githubusercontent.com/31564517/215287457-b294bb82-7a6c-4ca7-b014-fd90fe6672c0.png)

![image](https://user-images.githubusercontent.com/31564517/235321965-d3d6df76-a561-44fc-bad1-410785d6ef2c.png)



