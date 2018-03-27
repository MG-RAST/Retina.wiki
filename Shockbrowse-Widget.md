### overview
The Shockbrowser is a Retina widget that allows a finder / explorer like view and access to a SHOCK data store. It is highly configurable to support multiple views on the data, like node information, permissions and previews of attached files. It allows for upload, download and deletion of files as well as editing of node attributes and permissions.

You can add custom views and preset filters, virtual directories, custom buttons and more. The next section provides a short tutorial on Shockbrowser customization. The final section lists all options with descriptions and defaults.

### shockbrowser customization
To add a shockbrowser to your page you only need a very minimal setup. All that is required is the base URL of a SHOCK data server and a target div on the web page. Lets assume you have the setup from the basic tutorial with some slight modifications.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta http-equiv="content-type" content="text/html; charset=UTF-8">

    <title>Retina Turorial</title>
    <link rel="icon" href="images/favicon.ico" type="image/x-icon">
    
    <!-- bootstrap style-->
    <link rel="stylesheet" href="Retina/css/bootstrap.min.css">
    
    <!-- json-editor style-->
    <link rel="stylesheet" href="Retina/css/jsoneditor.mins.css">

    <!-- custom style-->
    <link rel="stylesheet" href="css/tutorial.css">
    
    <!-- javascript files-->
    <script type="text/javascript" src="Retina/js/stm.js"></script>
    <script type="text/javascript" src="Retina/js/retina.js"></script>
    <script type="text/javascript" src="Retina/js/jquery.min.js"></script>
    <script type="text/javascript" src="Retina/js/bootstrap.min.js"></script>

    <!-- config file-->
    <script type="text/javascript" src="js/config.js"></script>
    
    <!--initialization-->
    <script type="text/javascript">
    jQuery(document).ready(function() {
	stm.init({});
        Retina.init({ widget_resource: "widgets" });
        Retina.load_widget("shockbrowse").then( function () {
            Retina.Widget.create("shockbrowse", { "target": document.getElementById("content")});
        });
    });
    </script>
    
  </head>
  <body>
    <div class="container">
        <h2>Shockbrowser Demo</h2>    

        <div id="content"></div>
    </div>
  </body>
</html>
```

A few things are modified from the basic setup. One additional stylesheet is loaded, ``jsoneditor.min.css``. It contains the styles for the JSON editor that is used to view and edit node attributes. The HTML content is wrapped in a class container div from bootstrap, which makes it look a little nicer. Finally we obviously do not want to load and create the tutorial widget, but the shockbrowse widget. Please note that it is entirely possible to load multiple different widgets onto the same page.

The final configuration you have to make is providing the URL of the SHOCK data server. Per default, the shockbrowse widget looks at the ``RetinaConfig.shock_url`` variable. So we make our ``config.js`` look like this (exchange ``http://my.shock.url`` with the base URL of you shock server).

```javascript
RetinaConfig = {
  "shock_url": "http://my.shock.url"
}
```

### options
* **shockBase** - URL of the SHOCK server to interact with, default is ``RetinaConfig.shock_url``
* **width** - width of the browser in pixel, default is ``1550``
* **height** - height of the browser in pixel, default is ``800``
* **initialFileDetailRatio** - initial size ratio between file and info section, default is ``0.5`` (both equal size)
* **title** - text displayed in the title bar, default is ``SHOCK browser``
* **autoSizeAtStartup** - boolean to set the initial size to fit into the current browser window, default is ``false``  

* **showFilter** - boolean whether the filter section is visible, default is ``true``
* **showTitleBar** - boolean whether the title bar is visible, default is ``true``
* **showResizer** - boolean whether the rezise buttons and corner are visible, default is ``true``
* **middleResize** - boolean whether the middle bar should allow resizing, default is ``true``  

* **showToolBar** - boolean whether to show the toolbar, default is ``true``
* **enableUpload** - boolean whether upload is enabled, default is ``true``
* **enableDownload** - boolean whether download is enabled, default is ``true``
* **enableCompressedDownload** - boolean whether download as zip is enabled, default is ``true``
* **showUploadPreview** - boolean whether a preview is shown for files selected for upload, default is ``true``  

* **showDetailBar** - boolean whether the detail bar is visible, default is ``true``
* **showDetailInfo** - boolean whether the detail option 'info' is available, default is ``true``
* **showDetailAttributes** - boolean whether the detail option 'attributes' is available, default is ``true``
* **showDetailACL** - boolean whether the detail option 'acl' is available, default is ``true``
* **showDetailPreview** - boolean whether the detail option 'preview' is available, default is ``true``
* **keepSelectedFileAfterRefresh** - boolean whether the selected file should stay selected after a display update, default is ``true``  

* **showStatusBar** - boolean whether the status bar at the bottom is displayed, default is ``true``  

* **showTopSection** - boolean whether the top section is visible, default is ``true``  

* **customButtons** - array of objects that represent buttons in the toolbar. The objects have the properties:
  * *title* - string to be set as hover over title of the button  
  * *id* - string, optional, will be set as the id attribute of the button  
  * *image* - string, the path to the image the button should show  
  * *callback* - function, the function to be called when the button is clicked  

* **detailType** - one of ``[ info, attributes, acl, preview ]`` indicating the initial display when selecting a file, default is ``info``  

* **presetFilters** - hash of field name -> field value that is always added to the filter, default is ``{}``
* **querymode** - ``[ full | attributes ]`` determines which part of the node to search in, default is ``attributes``
* **keylist** - array of hashes of items in the filter list. The form of the hash is ``{ "name": "$filter_url_param", "value": "$label_in_filter_list" }``, default is ``{}``,
* **blacklist** - hash of file names pointing to true to not show up, default is ``{}``
* **dropdownFilters** - array of string, list of the attributes to be shown as dropdown filters, default is ``[]``
* **disableCustomFilter** - boolean, set to true to hide custom filter, default is ``false``  

* **folderFilters** - array of objects of the following format: ``[ { attribute, title, dropdown }, { ... }, ... ]``, default is ``[]``
* **folderFiltersExclusive** - boolean, if true only one of the sets is active at any one time. If false, multiple sets of filters can be combined. Default is ``true``.  

* **previewChunkSize** - size in bytes that is loaded from the server for the preview of a file, default is ``2048`` (2 KB)
* **uploadChunkSize** - size in bytes uploaded to the server per chunk, default is ``10485760`` (10 MB)
* **currentLimit** - maximum number of files loaded initially and whenever scrolling to the bottom, default is ``100``
* **authHeader** - authentication header used when interacting with the server, default is ``{}``
* **customPreview** - optinally provided custom function for node preview, receives an object with the selected node (node), the first previewChunkSize bytes of the file (data) and the error if exists (error), must return the HTML to be displayed in the preview section. Default is ``false``
* **customMultiPreview** - optionally provided custom function for preview of multiple file selection, receives the list of selected files, must return the HTML to be displayed in the preview section. Default is ``false``
* **autoDecompress** - automatically decompress compressed files after upload without asking the user, default is ``false``
* **autoUnarchive** - automatically unpack archives after uploading without asking the user, default is ``false``
* **hasExpiration** - set expiration time for uploads, default is off (empty string). in format of \d+[MHD] where M = minute, H = hour, D = day, default is ``null``
* **deleteOriginalArchive** - automatically delete the original archive after it has been unpacked successfully, default is ``true``  

* **uploadRestrictions** - array of objects with the attributes 'expression' which is a regular expression to match a filename and 'text' which will be displayed as an error alert to the user. Filenames that match will not be able to be uploaded. Default is ``[]``  

* **preUploadCustom** - function that gets called when a file is selected for upload. Receives the file as a parameter. This function must return a promise that resolves passing two parameters. The first is the HTML to be displayed before the commence upload button. The second is a boolean indicating whether this file may be uploaded or not. Default is ``false``  

* **fileUploadCompletedCallback** - function to be called when a file upload has completed. Gets passed the created node. Default is ``false``
* **allFileUploadCompletedCallback** - function to be called when a selection of multiple files has completed uploading. Gets passed all created nodes. Default is ``false``
* **fileDeletedCallback** - function to be called when a file has been deleted. Gets passed true upon success and false upon error and as the second parameter the node object. Default is ``false``
* **autoUploadRefresh** - boolean of whether the file list should be automatically refreshed after an upload or delete has completed. Default is ``false``  

* **calculateMD5** - boolean wheather md5 sum should be calculated on the source file and automatically compared with the taget file. Default is ``false``.
* **MD5chunksize** - size in bytes of the chunks for incremental MD5sum calculation. Default is ``10485760`` (10 MB)
* **fileDoneAttributes** - object of attributes to set for any uploaded file, default is ``{}``  

* **fileSectionColumns** - array of objects with the following attributes:
  * *path* - string of the path within the node (i.e. file.name) to the attribute to list  
  * *name* - string to be displayed as the column header  
  * *width* - HTML width string of the column, percentage values are advised  
  * *type*  - type of the column for formatting, supported values are date, size, file and string  
  * *align* - HTML align value of the column  
  * *sortable* - boolean whether this column may be sorted by clicking on the column header
  Default is ``[ { "path": "file.name", "name": "filename", "sortable": true } ]``  

* **enableDrag** - boolean whether to allow dragging of file objects. Default is ``false``  

* **requireLogin** - boolean to determine if updateData can be called without a login (false = get data without login, true = do not get data without login) default is ``false``
* **initialLoadCallback** - function to call when the updateData has completed for the first time. Default is ``false``  

* **order** - stringified object path to order the file list by, default is ``last_modified``
* **direction** - string, either 'asc' or 'desc' representing ascending and descending sort order respectively, default is ``desc``
* **allowMultiselect** - boolean to indicate whether multiple files may be selected at a time, default is ``false``
* **allowMultiFileUpload** - boolean to indicate whether multiple files may be selected for upload at a time, default is ``false``
* **fileList** - list of SHOCK node objects that are currently displayed in the file section. This is a a read-only property.