# Installation
## Github
Download or clone whole repository [Rberry](https://github.com/pj1985/rberry) and place in the htdocs (or similar folder on web server).

## Dependencies
Raspberry framework requires Apache (or other web server with PHP) with PHP 7 installed and enabled. 
Rberry uses several javascript libraries, that can be accessed from CDN (by default provided in config file) or you can download and installed locally:
* Chart JS (https://www.chartjs.org/) for charts
* Font Awesome for icons (https://fontawesome.com/)
* Bootstrap as frontend toolkit (https://getbootstrap.com/)

Paths to libraries are stored in [/rberry/app/config.ini](https://github.com/pj1985/rberry/wiki/Get-Started/_edit#basic-configuration)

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
For configuration of the framework, you need to modify only **/app/config.ini** file. To start working with framework and open screen creator, you need to configure at least [database connection](https://github.com/pj1985/rberry/wiki/Get-Started/_edit#database-connection).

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

Example of connect string for MySQL stored in config.ini file:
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

Example of the page configuration file:
```
{
 "name": "form_city",
 "template": "Simple",
 "settings": {
  "title": "Form City",
  "permission": "",
  "js": "",
  "css": "",
  "category": "form",
  "desc": ""
 },
 "before": {
  "Process": {
   "get_id": {
    "type": "SQL",
    "desc": "Obtain ID",
    "code": "select max(id_city)+1 as i_id from L_CITY",
    "mapping": "i_id",
    "binds": "",
    "message": ""
   }
  },
  "Check": {}
 },
 "page": {
  "sort": [
   "d_blaank",
   "d_top"
  ],
  "d_top": {
   "label": "",
   "label_class": "",
   "col": "",
   "small": "N",
   "tooltip": "",
   "margin": "",
   "bg_color": "",
   "shadow": "shadow",
   "padding": "",
   "flex_width": "",
   "flex_height": "",
   "float": "",
   "class": "",
   "show_if": "",
   "show_if_txt": "",
   "read_if": "",
   "read_if_txt": "",
   "permission": "",
   "badge_text": "",
   "badge_color": "",
   "border": "dark",
   "border_radius": "rounded",
   "template": "container",
   "position": "",
   "flex_align_items": "",
   "flex_align_self": "",
   "flex_justify_content": "",
   "flex_grow": "",
   "flex_direction": "column",
   "flex": "Y",
   "carausel_active": "",
   "collapse_show": "",
   "type": "div",
   "sort": [
    "d_center",
    "d_bottom"
   ],
   "parent": "Start"
  },
  "d_bottom": {
   "label": "",
   "label_class": "",
   "col": "",
   "small": "N",
   "tooltip": "",
   "margin": "3",
   "bg_color": "",
   "shadow": "",
   "padding": "",
   "flex_width": "25",
   "flex_height": "",
   "float": "",
   "class": "",
   "show_if": "",
   "show_if_txt": "",
   "read_if": "",
   "read_if_txt": "",
   "permission": "",
   "badge_text": "",
   "badge_color": "",
   "border": "",
   "border_radius": "",
   "template": "btn-group",
   "position": "",
   "flex_align_items": "",
   "flex_align_self": "",
   "flex_justify_content": "",
   "flex_grow": "",
   "flex_direction": "",
   "flex": "Y",
   "carausel_active": "",
   "collapse_show": "",
   "type": "div",
   "sort": [
    "b_back",
    "b_create"
   ],
   "parent": "d_top"
  },
  "i_key": {
   "label": "Key",
   "label_class": "",
   "col": "",
   "small": "N",
   "tooltip": "",
   "margin": "",
   "bg_color": "",
   "shadow": "",
   "padding": "2",
   "flex_width": "",
   "flex_height": "",
   "float": "",
   "class": "",
   "show_if": "",
   "show_if_txt": "",
   "read_if": "",
   "read_if_txt": "",
   "permission": "",
   "badge_text": "",
   "badge_color": "",
   "subtype": "text",
   "placeholder": "",
   "mandatory": "Y",
   "type": "input text",
   "parent": "d_center"
  },
  "i_name": {
   "type": "input text",
   "label": "Name",
   "tooltip": "",
   "mandatory": "Y",
   "permission": "",
   "parent": "d_center",
   "padding": "2"
  },
  "i_valid_from": {
   "label": "Valid From",
   "label_class": "",
   "col": "",
   "small": "N",
   "tooltip": "",
   "margin": "",
   "bg_color": "",
   "shadow": "",
   "padding": "2",
   "flex_width": "",
   "flex_height": "",
   "float": "",
   "class": "",
   "show_if": "",
   "show_if_txt": "",
   "read_if": "",
   "read_if_txt": "",
   "permission": "",
   "badge_text": "",
   "badge_color": "",
   "subtype": "date",
   "placeholder": "",
   "mandatory": "N",
   "type": "input text",
   "parent": "d_center"
  },
  "i_valid_to": {
   "label": "Valid To",
   "label_class": "",
   "col": "",
   "small": "N",
   "tooltip": "",
   "margin": "",
   "bg_color": "",
   "shadow": "",
   "padding": "2",
   "flex_width": "",
   "flex_height": "",
   "float": "",
   "class": "",
   "show_if": "",
   "show_if_txt": "",
   "read_if": "",
   "read_if_txt": "",
   "permission": "",
   "badge_text": "",
   "badge_color": "",
   "subtype": "date",
   "placeholder": "",
   "mandatory": "N",
   "type": "input text",
   "parent": "d_center"
  },
  "d_blaank": {
   "label": "",
   "label_class": "",
   "col": "",
   "small": "N",
   "tooltip": "",
   "margin": "2",
   "bg_color": "",
   "shadow": "",
   "padding": "2",
   "flex_width": "",
   "flex_height": "",
   "float": "",
   "class": "",
   "show_if": "",
   "show_if_txt": "",
   "read_if": "",
   "read_if_txt": "",
   "permission": "",
   "badge_text": "",
   "badge_color": "",
   "border": "",
   "border_radius": "",
   "template": "",
   "position": "",
   "flex_align_items": "",
   "flex_align_self": "",
   "flex_justify_content": "",
   "flex_grow": "",
   "flex_direction": "",
   "flex": "Y",
   "carausel_active": "",
   "collapse_show": "N",
   "type": "div",
   "sort": [],
   "parent": "Start"
  },
  "b_back": {
   "label": "Back",
   "label_class": "",
   "col": "",
   "small": "N",
   "tooltip": "",
   "margin": "",
   "bg_color": "",
   "shadow": "",
   "padding": "2",
   "flex_width": "",
   "flex_height": "",
   "float": "",
   "class": "",
   "show_if": "",
   "show_if_txt": "",
   "read_if": "",
   "read_if_txt": "",
   "permission": "",
   "badge_text": "",
   "badge_color": "",
   "color": "info",
   "size": "",
   "fa": "",
   "action": "",
   "goto_page": "report_city",
   "mapping": [],
   "refresh": "",
   "click_js": "",
   "modal": "",
   "ignore_valid": "Y",
   "type": "button",
   "parent": "d_bottom"
  },
  "b_create": {
   "label": "Create",
   "label_class": "",
   "col": "",
   "small": "N",
   "tooltip": "",
   "margin": "",
   "bg_color": "",
   "shadow": "",
   "padding": "2",
   "flex_width": "",
   "flex_height": "",
   "float": "",
   "class": "",
   "show_if": "",
   "show_if_txt": "",
   "read_if": "",
   "read_if_txt": "",
   "permission": "",
   "badge_text": "",
   "badge_color": "",
   "color": "primary",
   "size": "",
   "fa": "",
   "action": "goto",
   "goto_page": "report_city",
   "mapping": [],
   "refresh": "",
   "click_js": "",
   "modal": "",
   "ignore_valid": "N",
   "type": "button",
   "parent": "d_bottom"
  },
  "i_id": {
   "label": "",
   "label_class": "",
   "col": "",
   "small": "N",
   "tooltip": "",
   "margin": "",
   "bg_color": "",
   "shadow": "",
   "padding": "2",
   "flex_width": "",
   "flex_height": "",
   "float": "",
   "class": "",
   "show_if": "",
   "show_if_txt": "",
   "read_if": "",
   "read_if_txt": "",
   "permission": "",
   "badge_text": "",
   "badge_color": "",
   "type": "input hidden",
   "parent": "d_center"
  }
 },
 "after": {
  "Check": {
   "check": {
    "type": "SQL",
    "level": "danger",
    "btn": "b_create",
    "message": "Name already exists",
    "el": "i_name",
    "desc": "",
    "code": "select 1 from L_CITY where t_name = :i_name",
    "binds": "i_name"
   }
  },
  "Process": {}
 }
}
```

## CSS and Style
HTM Templates for rendering pages use standard Bootstrap classes. Style of the components depends on the provided bootstrap css file (or css min file). You can build your css file directly in rberry\ui\css folder from scss or you can use online boostrap builder to generate css file (https://bootstrap.build/app)


# Usage
## Create Application
To create new application (set of pages with specific menu and style) you need to create new folder in /assets folder (for example demo). Here you need to create application configuration file _meta.j with at least application name (app_name) and used theme (theme). You can change both later via Screen Creator (folder name can't be changed via screen creator). You can access screen creator for new application with url: http://yourhost/rberry/demo/edit (demo is name of the created folder).<br>
```
{
 "theme": "boot",
 "app_name": "Demo" 
}
```
To setup general application settings click on the button in the top right corner of screen creator next to the page name. You can setup here:
- **CSS Bootstrap File Name** - name of the file placed in the /rberry/ui/css folder. 
- **Application Name** - Name of the application shown on the home page
- **Use Login** - Enable or disable login for users. If enabled, you need to create usr table in the database (script stored in \rberry\db\sql). 
- **Use Permissions** - Not used yet. 

### Menu Configuration
In the application configuration screen you can setup menu for home page and navigation toolbar. In the menu configuration you can set:
- **Group** - "HOME" - Menu entry will be placed on the home screen as a card, "TOP" - Menu entry will be placed on the top navigation toolbar
- **Menu** - Menu group in which menu entry will be shown
- **Item** - Name of the menu entry
- **Page** - Page name (file name without postfix)
- **Permission** - Not used yet
- **Icon** - Font-awesome class to show icon on the home page card
- **Description** - Description text for the menu entry (shown on home page)


## Create Page
To create new page open Screen Creator (http://yourhost/rberry/demo/edit demo is name of the application folder) in web browser, specify name for the page (top right corner of the screen creator) and you can start adding and configuring elements (see quick user guide https://github.com/pj1985/rberry/wiki/Quick-User-Guide for start). After adding elements on the page (inputs, buttons, tables,..) you can publish (save) page and run in run mode (button in the toolbar). 

To setup basic page settings click on the 5th button in the toolbar of the Screen Creator. In the page settings, you can set:
- **Page Title** - used as standard page title 
- **Description** - used for documentation (shown in the card, when browsing pages in the Screen Creator)
- **Page Category** - used for page categorization (there is also icon shown on the page card based on the category when browsing pages in Screen Creator)
- **Permissions** - Not used yet
- **Javascript** - Custom javascript rendered on the page
- **CSS Style** - Custom css rendered on the page

## Elements Configuration
For creating new HTML elements right click on the respective place in the page tree in the right panel of the Screen Creator and choose element you would like to create. If you right click on the div, new element will be created inside this div. You can't change change element type after creating. You can reorder elements (and divs with underlying elements) with drag and drop functionality (start drag on the icon next to the element). 

If you want to open configuration for specific element click on the element name in the page tree or double click directly on the rendered element in the page preview.

![Screen](https://github.com/pj1985/rberry/blob/master/scr2.png )

The element configuration window (modal popup) contains header section where you define unique element ID and parent div (div elements can be reorganized only via drag&drop function in the page tree) and main area with element configuration organized in the tabs. Except common parameters, every element type contains different set of configurable parameters. 

Some of the parameter text fields contain context menu helpers (right mouse button) with recommended values (for example for binding input parameters in SQL in mapping fields, recommending modal divs for buttons,..). Description for the parameters is shown always under parameter label.

Parameters can have default values, that are automatically set for the new element. This can be modified in the element type configuration in **/rberry/ui/js/type.js** for every parameter.

Some of the parameters, that are rendered as text (for example labels), can contain specific {{ i_input }} syntax for placing values from input elements. 

### Colors Configuration ###

For better styling reasons you can use only basic bootstrap color schema for coloring the components. If you want to change one of the color from the schema, create your own bootstrap template (css file) with custom colors. For more info see Bootstrap documentation (https://getbootstrap.com/docs/4.0/utilities/colors/)

Basic colors:
- primary
- secondary
- success
- danger
- warning
- info
- light
- dark

### Common Configuration ###
There are several parameters, that can be set for all element types. Parameters, that can be set for all element types, are defined by **/rberry/ui/js/type.js** in section common and rendered (most of them) with **/rberry/ui/templates/common.htm**. 

There are 4 type of parameters, that can be set for most of the elmenets:

- **Common parameters** - general parameters like label, label class, small, tooltip, component shadow..
- **Layout parameters** - layout parameters for elements like padding, margin and how they are placed within the flex system (aligning, stretching,..)
- **Render conditions** - you can define conditions (SQL or javascript types) for rendering the compoment or setting the compomenet to be read only.
- **Badge** - many elements can have badge (small notificaiton icon with info) to show some value. Here you can set text (you can use input replace syntax - {{ i_input }}) and color for this.

### div ###
 
Div represents standard HTML div and is main element for organizing other elements to specific layout. 
