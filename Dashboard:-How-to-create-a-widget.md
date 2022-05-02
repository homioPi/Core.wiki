In order to create a dashboard widget, you need to create an extension. More information about that can be found [[here|Extensions: How to create an extension]].

## The main.php (or main.html) file
The `main.php` (or `main.html`) file contains the widget's HTML-part (content). The content of the widget can be made dynamic using [PHP](https://php.net/). Please note that PHP is not supported (and thus will be rendered as plain text) when using the `.html` extension.

## The widget.css file
The `widget.css` file contains all styles for the widget. Only plain [CSS](https://www.w3schools.com/css/) can be used. There is no need to 'scope' the styles, this will be handled this for you.

## The widget.js file
The `widget.js` file contains all the [Javascript](https://www.w3schools.com/js/) code for the widget. The use of [jQuery](https://jquery.com/) is supported.

All contents of the `widget.js` file should be wrapped in a [class](https://www.w3schools.com/js/js_classes.asp). The name of the class doesn't need to by anything specific, but we recommend using `Widget`. The constructor is called when the widget is being loaded, with the widget element passed as the first argument.

An example `widget.js` file might look like this:
```
class Widget {
    constructor(elem) {
        // Store the widget element as a jQuery object
        this.$elem = $(elem);
        
        // Change the text inside the widget
        this.setText('This text has been set by jQuery!');
    }

    setText(text) {
        this.$elem.text(text);
    }
}
```

## File structure
```
extension/
└── features/
    └── dashboard/widgets/
        └── some-widget/
            ├── main.php or main.html
            ├── widget.css
            └── widget.js
```