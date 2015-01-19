# Using Dialogs

In this chapter, we're going to learn how to use dialogs. StarUML provides the following Dialogs:

__File-related Dialogs__

* Open Dialog
* Save Dialog

__Message-related Dialogs__

* Error Dialog
* Alert Dialog
* Info Dialog
* Simple Dialog
* Toast

__Input-related Dialogs__

* Text Dialog
* Select Radio Dialog
* Select Dropdown Dialog
* Color Dialog
* Font Dialog

__Element-related Dialogs__

* Element Picker Dialog
* Element List Picker Dialog
* Element List Editor Dialog

## File-related Dialogs

You can use __Open Dialog__ and __Save Dialog__ to allow users to choose files or directories. To show the Dialogs, use __FileSystem__ module. Please refer to [API Docs](http://starumldocs-7a0.kxcdn.com/2.0.0/api/index.html) for full specification of API.

### Open Dialog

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

### Save Dialog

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
