This section will cover how Widgets and Renderers work together. It presumes you have completed the [previous section](getting-started). Now that the basic setup is done, we look at the tutorial widget. Open the ``widget.tutorial.js`` in your widget directory in your favorite text editor.

```
(function () {
    var widget = Retina.Widget.extend({
	about: {
            title: "Tutorial Widget",
            name: "tutorial",
	    version: 1,
            author: "Tobias Paczian",
            requires: [ ]
        }
    });

    widget.setup = function () {
	return [ ];
    }
    
    widget.display = function (params) {
	params.target.innerHTML = "<p>Hello World</p>";
    };

})();
```