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
	* /ui/templates/* - UI component templates (for buttons, inputs, tables..)
	* /ui/fonts/* - specific fonts (ttf files)
	* /ui/images/* - image files
	* /ui/js/gs.js - Screen creator javascript code
	* /ui/js/help.js - Help text for Screen Creator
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
Connection to database is provided by SQL class from Fat-Free Framework, which is basically superset of the php PDO class. The connection is created in /app/gen_common class and uses 3 paremters from /app/config.ini file - db (DB Connection), user_id (DB user), password (password).

SQL class supports following database engines:
- MySQL
- sqlite
- PostgreSQL (pgsql)
- SQL Server (sqlsrv)
- Oracle (OCI) (you have to have driver installed and configured for php)
- ODBC

Example of connect string for MySQL:
```db="mysql:host=db.server.sk;port=3306;dbname=db_test"```

## Advanced Configuration and Customization 

### Framework Common
Database connection, logging and error handling is placed in a simple gen_common class (/app/gen_common.php). You can modify or enhance this file, if you prefer specific features for database connections (sessions, authorization type, PDO parameters..). SQL class from F3 (fatfreeframework) is used, which is basically superset of the PHP PDO class, so you can utlizie the functions and options of the standard PDO driver (for more info about database connection see F3 help: https://fatfreeframework.com/3.6/sql). Log files are stored (standard for F3) in /logs/ folder and files are created per day (one file for all applications). If you want to change the structure of the log, you can modify gen_common->wlog function. gen_common->error function is standard general error handler for framework (if page generation crash).
	
### Routes
**/app/routes.ini** file contains framework routing. Here you can find 3 sections:
* Login pages - you don't need to modify these routes if you want to use framework login. If you want to use some external authentification, you can change routes here
* Application routes - These are standard runtime routes, you don't need to modify these
* Screen Createor routes - If you want to hide screen creator (you only want runtime mode), you can comment out these routes

### Templates Enhancement

You can easily enhance or change page rendering with changing element configurations and its template. There are 2 main parts you need to change to modify the way, how the page is rendered.

**1. Element metadata** - defines, what can be configured via screen creator. It basically describes the parameter names and its type (how it is presented in Screen Creator - text, textarea, select,..). This can be defined in **/ui/js/type.js** file. In this file you will find common part - these are parameters, that can be configured for every element - and specific elements (for example table, text, button,..). For every element type (or common) there are parameters, that can be set in configuration (and shown in Screen Creator for configuration). Here you can add new parameter prototype, that can be later used in template.

**Example of "text" element type in type.js file:** <br>
```
"text":{
		"subtype":{
			"type":"select",
			"values":["", "h1", "h2", "h3", "h4","h5", "h6"],
			"label":"Heading",
			"tooltip":"Heading",
			"mandatory":"",
			"default":"",
			"tab":"Common"
		},		
		"color":{
			"type":"select",
			"values":["primary", "secondary", "success", "info", "warning", "danger", "light", "dark", "body", "muted", "black-50"],
			"label":"Color",
			"tooltip":"Text color",
			"mandatory":"",
			"default":"",
			"tab":"Common"
		},
		"text":{
			"type":"textarea",
			"label":"Text",
			"tooltip":"Text",
			"mandatory":"",
			"default":"",
			"tab":"Common",
			"col":"12"
		}
	}
```
 
For every parameter you can define how it will be shown in Screen Creator:

- type - type of field for attribute configuration : text, textarea, select, table, color
- label - label for field
- tooltip - text defined as help for the configuration
- mandatory - Y/N mandatory field
- default - default value for field
- tab - in which tab of Screen creator screen the field will be shown
- helper - context helper (right click) defined for the field: context-input, context-button, context-page, context-css-text, context-css-flex, context-permission, context-fa, context-element, context-modal

**2. Element Template** 
GUI templates for elements are stored in **/ui/temlates** folder. The Raspberry framework renders pages from templates using configuration defined for pages (based on the type.js element prototypes). Fat-Free templating engine is used, so you can use any syntax in the documentation: https://fatfreeframework.com/3.6/views-and-templates

For standard elements (not more complex like divs or tables) whole configuration is stored in @T_GUI object, so you can reference element parameters from this variable.

Example:
```
<check if="{{ @T_GUI->fa != '' }}">
	<span class="icon {{ @T_GUI->fa }}"></span>
</check>
```

If you create whole new element you should create new template file (in /ui/temlates) and add path to ui/Screen_template.htm file. Template for new element should be enclosed in the <check> condition for element prototype. Element prototype is stored in variable @T_CODE.

Example of the template for text element:
```
 <check if="{{ @T_CODE=='text' }}">
	<div class="form-group 
	{{ @T_COMMON }}
	  <check if="{{ @T_GUI->subtype != '' }}">
		{{ @T_GUI->subtype }} 
	 </check>
	  <check if="{{ @T_GUI->color != '' }}">
		text-{{ @T_GUI->color }} 
	 </check>
	 {{ @T_GUI->class }}
	">
    <span id="{{ @T_ID }}">{{ @T_GUI->text }}</span>
	</div>
</check>
```

# General
Raspberry framework has two main jobs to do:
1. Renders pages based on the one-file page configuration (JSON format) from prepared templates.
2. Helps user to easily prepare page configuration with Screen creator

## Page Render Lifecycle
Page rendering in Raspberry has basically two modes - preview mode and run mode. Preview mode is GUI generated from templates without data and shown in part of the Screen creator. Run mode is live page rendering mode, where all data is loaded into components (tables, data cards, charts,..) and all processes and checks are fired. To access the page in live (run) mode, you can access URL: 
> http://yourhost/rberry/application/run/page_name.

Run mode page rendering consists of several steps:
1. Meta generation - Loading bootstrap theme, check or redirect login, home redirect, menu rendering
2. Get POST/GET parameters
3. Execute SQL before processes 
4. Generate HTML page tree (based on the page configuration file) from templates
5. Load data to components (for tables, data cards, charts an progress bars)

When the button is clicked on the page, these steps are executed:
1. Javascript after checks (checks on client side in JS)
2. Javascript after processes (executed on client side in JS)
3. Get POST parameters
4. Execute SQL checks defined for button or general SQL checks
5. Execute SQL after processes defined for button or general SQL processes
6. Go to page (if defined)

## Page Configuration File
Easy way to prepare page configuration file (page.j stored in the application folder) is to access Screen creator (http://yourhost/rberry/application/edit) and configure the page with live page preview (you can see, how the page will look like in run mode). Other option is to edit the file directly.

Page configuration contains several parts:
1. name - page name
2. template - not used yet
3. settings - contains general page settings. Parameters:
	- title
	- permission - not used yet
	- js - custom javascript
	- cass - custom page css
	- category - form, report, detail, dashboard
	- desc - page description
4. before - contains two sections 
	- Process
		- type - SQL/JS
		- desc 
		- code 
		- mapping - comma separated list of elements used as output from SQL (for select statements)
		- binds - comma separated list of elements binded to SQL/JS
	- Check
		- type - SQL/JS
		- level - info, warning, danger
		- message - error message shown on the screen
		- el - comma separated list of elements, that should be mentioned in the message
		- desc - description
		- code 
5. page - contains page element tree
6. after - contains two sections - Check, Process
	- Process
		- type - SQL/JS
		- button - only execute if button (ID) is pressed
		- desc 
		- code 
		- binds - comma separated list of elements binded to SQL/JS
	- Check
		- type - SQL/JS
		- button - only execute if button (ID) is pressed
		- level - info, warning, danger
		- message - error message shown on the screen
		- el - comma separated list of elements, that should be mentioned in the message
		- desc - description
		- code 
		
Page element tree (under page section) contains list of all elements and "sort" array that contains ordering of the elements on top level. Every element contains information about his parent div (parameter "parent") or "Start" if the element is on the top level (start of the tree). Div element types can contain other elements (also another divs) and every div element contain its own "sort" array, which contains ordering of the child elements. From the tree point of view - div elements represent nodes (top node is Start) and other element types are leaves. Rendering of the page is done in the order of the page tree (from top to bottom).

## CSS and Style



# Usage
## Create Application
To create new application (set of pages with specific menu and style) you need to create new folder in /assets folder (for example demo). Here you need to create application configuration file _meta.j with at least application name (app_name) and used theme (theme). You can change both later via Screen Creator (folder name can't be changed via screen creator). You can access screen creator for new application with url: http://yourhost/rberry/demo/edit (demo is name of the created folder).<br>
```
{
 "theme": "boot",
 "app_name": "Demo" 
}
```
## Create Page
To create new page open Screen Creator (http://yourhost/rberry/demo/edit demo is name of the application folder) in web browser, specify name for the page (top right corner of the screen creator) and you can start adding and configuring elements (see quick user guide https://github.com/pj1985/rberry/wiki/Quick-User-Guide for start). After adding elements on the page (inputs, buttons, tables,..) you can publish (save) page and run in run mode (button in the toolbar). 
## Elements Configuration

