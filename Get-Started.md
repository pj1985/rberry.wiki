# Installation
## Github
Download or clone whole repository [Rberry](https://github.com/pj1985/rberry)

## Dependencies
Raspberry framework requires Apache (or other web server with PHP) with PHP 7 installed and enabled. 
Rberry uses several javascript libraries, that can be accessed from CDN (by default provided in config file) or you can download and installed locally:
* Chart JS (https://www.chartjs.org/) for charts
* Font Awesome for icons (https://fontawesome.com/)
* Bootstrap as frontend toolkit (https://getbootstrap.com/)

Paths to libraries are stored in /rberry/app/config.ini

Framework also utilize several js libraries, that are included withing project structure and lightweight PHP Fat Free Framework (https://fatfreeframework.com/3.6/home)

# Configuration

## Framework Structure
* /rberry
* * /app/gen_gui.php - core php framework code used for generating pages
* * /app/gen_common.php - common functions (logging, DB connection, error handling), that can be changed based on integration or running environment (specific DB)
* * /app/routes.ini - PHP routes for Screen creator and running application
* * /app/config.ini - Framework configurations - paths, DB connections, ..
* * /app/admin.php - authorization/authentification functions
* * /assets/* - 1 folder = 1 application. Application subfolder stores screen configurations in JSON format. 
* * /db/sql/* - SQL templates for various database systems
* * /lib/* - included libraries
* * /logs/* - log files
* * /tmp/* - runtime temporary files
* * /ui/* - Core htm templates for screen creator and general part of the screens (standard headers, javascripts, ..)
* * /ui/css/* - bootstrap css files 
* * /ui/fonts/* - specific fonts (ttf files)
* * /ui/images/* - image files
* * /ui/js/* - Screen creator javascript files
* * /ui/js/type.js - File with element template configuration. File stores metadata for screen creator - which parameters can be set for elements in screen creator
