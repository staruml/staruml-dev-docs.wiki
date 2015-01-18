# Adding Commands and Menus

In this chapter, we're going to learn how to make commands and to add menu items in __Menu Bar__ or in __Context Menus__.

## Make a command

A command is an execution unit that can be called by menu item, keyboard shortcuts or subparts of applications. All menu items such as __File > Open...__, __Edit > Copy__ have corresponding commands. So you must make a command first before to add a menu item. As shown in [Getting Started](GettingStarted), we will make a simple command showing a message in alert dialog.

First you have to defined an unique ID for a command. We will add a menu item under __Tools__ menu, so we defined as `"tools.helloworld"`. If you make an extension supports PHP code generator, then `"php.generate"` or `"yourID.php.generate"` are good candidates for command ID.

```javascript
var CMD_HELLOWORLD = "tools.helloworld";
```

And then, we will define a handler function that will be executed when the command is called.

```javascript
function handleHelloWorld() {
    window.alert("Hello, world!");
}
```

Finally, we need to register this command to __CommandManager__ by calling `register` method. The first parameter is the name of the command which will be shown in menu item. The second and third are command ID and handler function respectively.

```javascript
var CommandManager = app.getModule('command/CommandManager');
CommandManager.register("Hello World", CMD_HELLOWORLD, handleHelloWorld);
```

### Calling a command

Now we have a new "Hello World" command. It can be called by manually as follow:

```javascript
CommandManager.execute(CMD_HELLOWORLD);
``` 

The most of functionalities of StarUML are defined as commands so that you can call without defining duplicated functionality.

```javascript
var Commands = app.getModule('command/Commands');
console.log(Commands); // you can see all predefined command IDs
CommandManager.execute(Commands.FILE_OPEN); // === CommandManager.execute("file.open");
```

### Asynchronous command

Assume that you need to define a command that get some information by using HTTP request to a particular URL. This command is asynchronous. Waiting some actions from users or reading files using asynchronously APIs are also kinds of asynchronous commands. To define an asynchronous commmand, we have to use __Promise__ provided by JQuery.

```javascript
function handleAsynchronous() {
    var result = new $.Deferred(); // create Deferred object
    $.ajax({
        url: "...",
        success: function (data) {
            result.resolve(data); // call result.resolve when task complete
        },
        error: function (err) {
            result.reject(err); // call result.reject when task failed
        }
    });
    return result.promise(); // return Promise object
}
```

If you want to do something after an asynchronous command succeed or failed, use returned Promise object.

```javascript
var promise = CommandManager.execute(Commands.FILE_OPEN);
promise.done(function () {
    console.log("command complete");
});
promise.fail(function () {
    console.log("command failed");
});
```

## Add menus and menu items in Menu Bar

## Add menu items in Context Menus

