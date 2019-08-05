<p align="right"><img  width="50" src="https://github.com/pj1985/rberry/blob/master/rberry_mid.png"></p>
 
# Welcome to the Raspberry UI framework! 

## Start
Every user application has its own folder under **rberry/assets** folder. Application folder contains one file per every page (page_name.j) with complete page definition and one _meta.j file, that stores application configuration (for example menu, theme and so on).

To access screen creator for application (for example "demo") you can open browser and enter http://yourhost.com/rberry/demo/edit. "demo" part in the url is name of the folder (application name) in the rberry/assets.

To access user application (for example "demo") you can use http://yourhost.com/rberry/demo/run in your browser.

If you use login screen in your application, you can also access http://yourhost.com/rberry/demo/login.

## Screen Creator
![](https://github.com/pj1985/rberry/blob/master/screen.png)

### 1 Page structure tree
Left panel under "Page" part contains the page elements tree. You can add or remove components under "div" components by right clicking on element and selecting new element type. You can configure element by clicking on the element name in the tree or by double-clicking on the component in the screen preview (4). The elements on the page are rendered in the order they are defined in the structure tree. You can change order (or parent) by dragging to different location in the tree (dragging icon appears at the end of the element name). You can also change parent div in the element configuration window (after click on the name or double click on element in screen preview). Only "div" elements can contain child elements. 

### 2 Before page render
Before page render contains two parts - Process and Check. 
Process part contains two types of commands - SQL and Javascript. SQL process commands can be used to load data (or execute some commands) before the page is rendered (before the HTML is send to client). Javascript commands are executed on document ready part of the screen.
Checks are SQL or javascript commands used to generate some messages on the screen (or stop other processing in case of error checks). Same as in the Process part - SQL commands are executed before page render on the backend and javascript commands are executed on document ready. Checks can be of 3 severity levels - info, warning, error. Only errors will stop processing/rendering. 
### 3 After page render
After page render also contains two parts - Check and Process (different order as in Before)
Two types of checks - SQL and javascript. Javascript checks are executed on client side before page is submited, SQL checks are executed after page submit before after processes. Checks can be assigned to specific button click and can be of 3 severity levels - info, warning, error. Only errors will stop processing/rendering. 
### 4 Screen preview
You can see the preview of the created screen (generated live from page structure) in the right part of the screen. Components are rendered with screen creator default theme (bootstrap file defined in framework config). Running application can use different theme (bootstrap file defined in application configuration). You can double-click on the elements in the preview to open element configuration screen. You can't move the elements or create new elements - you can do that only in the structure tree. Screen preview is not connecting to database, so for example data in tables or select boxes are visible only in run mode. Also checks and processes are executed only in run mode (not preview mode).
### 5 Hide page structure tree
You can hide the page structure tree to see page preview full screen.
### 6 Page Configuration File
You can page configuration screen by clicking on the icon. In the text area you can see complete page configuration (you can copy paste page configurations this way). You can also import page configuration from external file (upload) or download whole page configuration.
### 7 Publish/Save
Publish page configuration to server (save to application folder). You can see changes in the run mode after publishing.
### 8 Open
Open page configuration from server (from application folder). 
### 9 Page configuration
You can set title, page type or other general settings for the page.
### 10 Run Page
Run page (in run mode) in separate window
### 11 Wizards
Open editor wizards to create page elements faster.
### 12 Logs
Open application logs
### 13 Application settings
You can define page theme (name of the bootstrap file) application menu and general settings (login, permissions,..)
### 14 Page Name
Name of the page, that is used as file name in the application folder. This name is used in URL and as goto value in the elements.
