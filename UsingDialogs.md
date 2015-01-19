# Using Dialogs

In this chapter, we're going to learn how to use dialogs. StarUML provides the following Dialogs:

__File Dialogs__

* Open Dialog
* Save Dialog

__Message Dialogs__

* Error Dialog
* Alert Dialog
* Info Dialog

__Input Dialogs__

* Input Dialog (single line text)
* Text Dialog (multi line text)
* Confirm Dialog
* Select Radio Dialog
* Select Dropdown Dialog
* Color Dialog
* Font Dialog

__Element Dialogs__

* Element Picker Dialog
* Element List Picker Dialog

__Toast__

* info
* warning
* error

## File Dialogs

You can use __Open Dialog__ and __Save Dialog__ to allow users to choose files or directories.
File-related Dialogs are defined in __FileSystem__ module. Please refer to [API Docs](http://starumldocs-7a0.kxcdn.com/2.0.0/api/index.html) for full specification of API.

Following is an example of __Open Dialog__ for choosing a text `*.txt` file.

```javascript
var FileSystem = require("filesystem/FileSystem");

FileSystem.showOpenDialog(false, false, "Select a text file...", null, ["txt"], function (err, files) {
    if (!err) {
        if (files.length > 0) {
            // User selected one or more files
        } else {
            // User canceled
        }
    } else {
        // Handle error
    }
});
```

Following is an example of __Save Dialog__ for getting a file name.

```javascript
var FileSystem = require("filesystem/FileSystem");

FileSystem.showSaveDialog("Save text as...", null, "Untitled.txt", function (err, filename) {
    if (!err) {
        if (filename) {
            // User selected a file name
        } else {
            // User canceled
        }
    } else {
        // Handle error
    }
});
```

## Message Dialogs

To show message Dialogs, use __Dialogs__ module.

```javascript
var Dialogs = app.getModule('dialogs/Dialogs');
```

There are three types of message Dialogs to show error, alert, and info.

```javascript
// Error Dialog
Dialogs.showErrorDialog("This is error message.");

// Alert Dialog
Dialogs.showAlertDialog("This is alert message.");

// Info Dialog
Dialogs.showInfoDialog("This is info message.");
```

All showing Dialogs are not synchronous call. So if you want to do something when user press OK button, you need to use callback function.

```javascript
var dlg = Dialogs.showInfoDialog("This is info message.");
dlg.done(function () {
    console.log("done.");
});
```

## Input Dialogs

Here are code examples to show dialogs to get user inputs.

__Input Dialog__ (single line text)

```javascript
var dlg = Dialogs.showInputDialog("Enter your name.");
dlg.done(function (buttonId, text) {
    if (buttonId === Dialogs.DIALOG_BTN_OK) {
        console.log("Your name is", text);
    } else {
        // User canceled
    }
});
```

__Text Dialog__ (multi line text)

```javascript
var dlg = Dialogs.showTextDialog("Enter your biography.", "Edit here...");
dlg.done(function (buttonId, text) {
    if (buttonId === Dialogs.DIALOG_BTN_OK) {
        console.log("Your bio is", text);
    } else {
        // User canceled
    }
});
```

__Confirm Dialog__

```javascript
var dlg = Dialogs.showConfirmDialog("Are you sure?");
dlg.done(function (buttonId) {
    if (buttonId === Dialogs.DIALOG_BTN_OK) {
        console.log("OK");
    } else {
        // User canceled
    }
});
```

__Select Radio Dialog__

```javascript
var options = [
    { text: "First", value: 1 },
    { text: "Second", value: 2 },
    { text: "Third", value: 3 }
];
var dlg = Dialogs.showSelectRadioDialog("Select one of the following items.", options);
dlg.done(function (buttonId, selected) {
    if (buttonId === Dialogs.DIALOG_BTN_OK) {
        console.log(selected);
    } else {
        // User canceled
    }
});
```

__Select Dropdown Dialog__

```javascript
var options = [
    { text: "First", value: 1 },
    { text: "Second", value: 2 },
    { text: "Third", value: 3 }
];
var dlg = Dialogs.showSelectDropdownDialog("Select one of the following items.", options);
dlg.done(function (buttonId, selected) {
    if (buttonId === Dialogs.DIALOG_BTN_OK) {
        console.log(selected);
    } else {
        // User canceled
    }
});
```

__Color Dialog__

```javascript
var dlg = Dialogs.showColorDialog("#ff0000"); // Initial color is red (#ff0000).
dlg.done(function (buttonId, color) {
    if (buttonId === Dialogs.DIALOG_BTN_OK) {
        console.log(color);
    } else {
        // User canceled
    }
});
```

__Font Dialog__

```javascript
var font = {
    face: "Helvetica",
    size: 20,
    color: "#ff0000"
};
var dlg = Dialogs.showFontDialog(font);
dlg.done(function (buttonId, font) {
    if (buttonId === Dialogs.DIALOG_BTN_OK) {
        console.log(font);
    } else {
        // User canceled
    }
});
```

## Element Dialogs

If you need to ask users to pick an model element, __ElementPickerDialog__ can be used as follow:

```javascript
var ElementPickerDialog = app.getModule('dialogs/ElementPickerDialog');

var dlg = ElementPickerDialog.showDialog("Select a Class", null, type.UMLClass);
dlg.done(function (buttonId, selected) {
    if (buttonId === Dialogs.DIALOG_BTN_OK) {
        console.log("You selected: ", selected);
    }
}); 
```

![ElementPickerDialog](https://github.com/staruml/staruml-dev-docs/blob/master/images/ElementPickerDialog.png?raw=true)

Or, you may need to constrain a list of elements which can be selected by users. Then you can use __ElementListPickerDialog__.

```javascript
var Repository = app.getModule('core/Repository'),
    ElementListPickerDialog = app.getModule('dialogs/ElementListPickerDialog');

var classes = Repository.select("@UMLClass");
var dlg = ElementListPickerDialog.showDialog("Select a set of Class", classes);
dlg.done(function (buttonId, selected) {
    if (buttonId === Dialogs.DIALOG_BTN_OK) {
        console.log("You selected: ", selected);
    }
}); 
```

![ElementListPickerDialog](https://github.com/staruml/staruml-dev-docs/blob/master/images/ElementListPickerDialog.png?raw=true)

## Toast

__Toast__ is a way to show a short message in some seconds. It appears on the top of diagram area and disappears automatically after some seconds.

```javascript
var Toast = app.getModule('ui/Toast');

Toast.error("This is an error message"); // Red color
Toast.warning("This is a warning message"); // Yellow color
Toast.info("This is an info message"); // Black color
```
