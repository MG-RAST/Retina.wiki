This section will cover how widgets and renderers work together. It presumes you have completed the [previous section](getting-started). Now that the basic setup is done, we look at the tutorial widget. Open the ``widget.tutorial.js`` in your widget directory in your favorite text editor.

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
	var widget = this;
	var target = params.target;
	
	params.target.innerHTML = "<p>Hello World</p>";

	return widget;
    };

})();
```

The first section extends the basic widget object and adds some administrative information. The requires array is a list of external libraries that the widget needs loaded to function. These libraries will be loaded from the directory specified in the ``library_resource`` in the Retina init function. The filenames must include the file ending. Retina will make sure that external libraries are not loaded more than once. These libraries are loaded when the widget is loaded and before any other functions are executed.

The setup function must return a list of functions that are called when the widget is loaded. These functions must return a promise. When all setup functions complete, the widget is loaded and the promise returned by ``Retina.load_widget`` fulfills.

When the create function is called on a widget, an instance of the widget is created. After creation, the display function of the widget will be called. This can be suppressed by passing true after the parameter attribute in the create function. In the case of our tutorial widget, the display function simply sets the innerHTML property of the target element to a paragraph containing the string `hello world`.

## adding a renderer
To add a renderer to our app, we first create a DOM element to host it. To do so, we modify the display function.

```
widget.display = function (params) {
    var widget = this;
    var target = params.target;

    var rendererTarget = document.createElement('div');
    target.appendChild(rendererTarget);
    
    return widget;
};
```