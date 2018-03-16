This set of small tutorials will give you an introduction on how to use and extend the retina framework. But what does the retina framework do?

Imagine you have a web page that features a table. The data for the table is located in a database on your server that makes it available via a REST API. You want your users to be able to filter and sort the table, then pick a row and show a detail view of that item. The detail view shows so text and a pie-chart.

You can use stm to connect to the database server and retrieve the data. The data is then rendered using the table renderer. You add a callback to the table that causes stm to retrieve detail information about the item from the database server and then show the result as some text and enhance it with the output of a pie-chart renderer.

To do this you create an HTML page that includes retina and stm and on page load instanciates your application widget. The widget handles the action flow. It initializes stm, it makes a call to get the data. It formats the data so it suits the table renderer, then instanciates the table renderer. It adds a callback to the table and has a function to have stm retrieve the detail data. It then displays the details and instanciates a pie-chart-renderer.

## directory setup
To setup your first retina webapp, create a folder to host your project and clone the Retina repository into it.

```mkdir RetinaTutorial
cd RetinaTutorial
git clone git@github.com:MG-RAST/Retina.git
```

Now copy the tutorial.html from the tutorial directory to your main directory. For your other resources you should create a couple of directories to keep things organized. Then copy the tutorial widget into your widget directory.

```cp Retina/tutorial/tutorial.html .
mkdir widgets css images js
cp Retina/tutorial/widget.tutorial.js widgets/
```

The root directory will host all of your html files (if you choose to have more than one). Stylesheets are placed in the css directory, images in the image directory. The js directory will host your config file (if you need one) and external libraries you want to include. The widgets directory holds all of the control widgets of you webapplication.

If you open the tutorial.html file in your browser, you will see the initial version of the tutorial app.

## HTML setup
Open the tutorial.html in your favorite text editor so we can take a closer look at what is happening.

```<!DOCTYPE html>
<html lang="en">
  <head>
    <meta http-equiv="content-type" content="text/html; charset=UTF-8">

    <title>Retina Turorial</title>
    <link rel="icon" href="images/favicon.ico" type="image/x-icon">
    

    <!-- bootstrap style-->
    <link rel="stylesheet" href="Retina/css/bootstrap.min.css">
    
    <!-- javascript files-->
    <script type="text/javascript" src="Retina/js/stm.js"></script>
    <script type="text/javascript" src="Retina/js/retina.js"></script>
    <script type="text/javascript" src="Retina/js/jquery.min.js"></script>
    <script type="text/javascript" src="Retina/js/bootstrap.min.js"></script>
    
    <!--initialization-->
    <script type="text/javascript">
    jQuery(document).ready(function() {
	stm.init({});
        Retina.init({ widget_resource: "widgets" });
        var field = document.getElementById("content");
        field.innerHTML = "This shouldn't be here!";
	Retina.load_widget("tutorial").then( function () {
            Retina.Widget.create("tutorial", { "target": document.getElementById("content")});
        });
    });
    </script>
    
  </head>
  <body>
    <h2>Welcome to the Retina Tutorial</h2>    

    <div class="content"></div>
    
  </body>
</html>
```