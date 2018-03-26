Now that we know about the different components of Retina, let us try a more complex example to get a better feel of the flow. As a base we assume that you have completed the previous tutorial steps.

For the extended example you additionally need to copy ``widget.tutorial2.js`` from the ``Retina/tutorial`` directory to your widgets directory and ``tutorial2.html`` to your base html directory. If you open this file in your browser, you will see the working app. In this section we will walk through the different parts that make the app work.

The changes to the HTML file are pretty minimal.

```javascript
jQuery(document).ready(function() {
	stm.init({});
        Retina.init({ widget_resource: "widgets" });
        Retina.load_widget("tutorial2").then( function () {
            Retina.Widget.create("tutorial2", { "target": document.getElementById("content")});
        });
    });
```

Essentially this is the same setup as before, except that the widget name has changed from tutorial to tutorial2. Then we adjust the title h2 a bit and put the content into a class content div from bootstrap to make it look a little bit nicer.

```html
<div class="container">

      <div style="text-align: center;"><h2>Welcome to the Bookstore</h2></div>
      
      <div id="content"></div>
    </div>
```