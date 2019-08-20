# Installation
## Github
Download or clone whole repository [Rberry](https://github.com/pj1985/rberry) and place in the htdocs (or similar folder on web server).

## Dependencies
Raspberry framework requires Apache (or other web server with PHP) with PHP 7 installed and enabled. 
Rberry uses several javascript libraries, that can be accessed from CDN (by default provided in config file) or you can download and installed locally:
* Chart JS (https://www.chartjs.org/) for charts
* Font Awesome for icons (https://fontawesome.com/)
* Bootstrap as frontend toolkit (https://getbootstrap.com/)

Paths to libraries are stored in /rberry/app/config.ini

Framework also utilize several js libraries, that are included within project structure and lightweight PHP Fat Free Framework (https://fatfreeframework.com/3.6/home)

# Configuration

## Framework Structure
* /rberry
	* /app/gen_gui.php - core php framework code used for generating pages
	* /app/gen_common.php - common functions (logging, DB connection, error handling), that can be changed based on integration or running environment (specific DB)
	* /app/routes.ini - PHP routes for Screen creator and running application
	* /app/config.ini - Framework configurations - paths, DB connections, ..
	* /app/admin.php - authorization/authentification functions
	* /assets/* - 1 folder = 1 application. Application subfolder stores screen configurations in JSON format. 
	* /db/sql/* - SQL templates for various database systems
	* /lib/* - included libraries
	* /logs/* - log files
	* /tmp/* - runtime temporary files
	* /ui/* - Core htm templates for screen creator and general part of the screens (standard headers, javascripts, ..)
	* /ui/css/* - bootstrap css files 
	* /ui/fonts/* - specific fonts (ttf files)
	* /ui/images/* - image files
	* /ui/js/* - Screen creator javascript files
	* /ui/js/type.js - File with element template configuration. File stores metadata for screen creator - which parameters can be set for elements in screen creator

## Basic Configuration
For configuration of the framework, you need to modify only /app/config.ini file. To start working with framework and open screen creator, you need to configure at least database connection.

* AUTOLOAD - path to framework PHP Core - you don't need to modify
* DEBUG - debug level of the framework
* APP_MODE - DEVEL or PROD
* LOGS - Path to store logs
* LOG_LEVEL (not fully utilized yet) - 0-no log, 1-error, 2-warning, 3-info, 4-trace, 5-trace-with-data 
* ONERROR - error handler function - you don't need to modify
* UI - path to UI temlates - you don't need to modify
* UPLOADS - not used yet
* GC_PROJ - name of the framework folder
* site - Name for screen creator
* **db** - DB Connection string
* **db_type** - type of database (ORACLE, MSSQL, MYSQL)
* sql_template - path to templates for generating SQL - you don't need to modify
* **user_id** - if you using user/password for DB connection
* **password** - if you using user/password for DB connection
* expiry -  Number of hours before session expires
* time_format - how timestamps look like on the pages
* max_kb - not used yet
* allowed - not used yet
* eurocookie - display eurocookie notices
* path_gui - path to gui folder 
* path_core - path to fremework core folder
* path_apps - path to application subfolders
* path_ui_templates - path to ui template files
* path_ui - path to core UI templates
* path_sql - path to SQL templates
* main_boot_css - path to main bootstrap css file
* path_jquery - path to jquery.min.js file
* path_popper - path to popper.min.js
* path_bootstrap_min - path to bootstrap.min.js
* path_charts - chart.js
* path_font_awesome - path to font-awesome.min.css
* path_chart_js - path to chart.js@2.8.0

## Database Connection

## Advanced Configuration and Customization 

### Framework Common
Database connection, logging and error handling is placed in a simple gen_common class (/app/gen_common.php). You can modify or enhance this file, if you prefer specific features for database connections (sessions, authorization type, PDO parameters..). SQL class from F3 (fatfreeframework) is used, which is basically superset of the PHP PDO class, so you can utlizie the functions and options of the standard PDO driver (for more info about database connection see F3 help: https://fatfreeframework.com/3.6/sql). Log files are stored (standard for F3) in /logs/ folder and files are created per day (one file for all applications). If you want to change the structure of the log, you can modify gen_common->wlog function. gen_common->error function is standard general error handler for framework (if page generation crash).
	
### Routes
/app/routes.ini file contains framework routing. Here you can find 3 sections:
* Login pages - you don't need to modify these routes if you want to use framework login. If you want to use some external authentification, you can change routes here
* Application routes - These are standard runtime routes, you don't need to modify these
* Screen Createor routes - If you want to hide screen creator (you only want runtime mode), you can comment out these routes

### Templates Enhancement

# General
## Page Render Lifecycle
## Page Configuration File
## CSS and Style
	
# Usage
## Create Application
To create new application (set of pages with specific menu and style) you need to create new folder in /assets folder (for example demo). Here you need to create application configuration file _meta.j with at least application name (app_name) and used theme (theme). You can change both later via Screen Creator (folder name can't be changed via screen creator). You can access screen creator for new application with url: http://yourhost/rberry/demo/edit (demo is name of the created folder).
<code>
{
 "theme": "boot",
 "app_name": "Demo" 
}
</code>
## Create Page
To create new page open Screen Creator (http://yourhost/rberry/demo/edit demo is name of the application folder) in web browser, specify name for the page (top right corner of the screen creator) and you can start adding and configuring elements (see quick user guide https://github.com/pj1985/rberry/wiki/Quick-User-Guide for start). After adding elements on the page (inputs, buttons, tables,..) you can publish (save) page and run in run mode (button in the toolbar). 
## Elements Configuration

