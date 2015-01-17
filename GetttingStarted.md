# Getting Started

Let's start to create an HelloWorld extension for StarUML 2. Full source codes of HelloWorld extension are available at https://github.com/staruml/HelloWorld.

## Create an extension

First we need to create an extension folder.

1. Open your extensions folder.
  * Mac OS X: `~/Library/Application Support/StarUML/extensions/user`
  * Windows: `C:\Users\<user>\AppData\Roaming\StarUML\extensions\user`
  * Linux: `~/.config/StarUML/extensions/user` 
2. Create a new folder `HelloWorld` in your extensions folder.

## Create `main.js`

Create `main.js` in the new extension folder. `main.js` is the entry point to be executed when StarUML is started.
Extensions should follow CommonJS style module because `requirejs` is used to load extensions.

```javascript
define(function (require, exports, module) {
    "use strict";
    // ...
});
```

## Load modules

StarUML provides several modules providing functions, classes, or events. To find all the modules, refer to [API reference](http://starumldocs-7a0.kxcdn.com/2.0.0/api/). To load a module, use `app.getModule()` function like as below:

```javascript
var MenuManager = app.getModule("menu/MenuManager");
```

We will create a command named `tools.helloworld` and add a menu item named `HelloWorld` under `Tools` menu. When user selects the menu item, the command will be executed to show alert dialog with message "Hello, World!".

```javascript
define(function (require, exports, module) {
    "use strict";

    var Commands       = app.getModule("command/Commands"),
        CommandManager = app.getModule("command/CommandManager"),
        MenuManager    = app.getModule("menu/MenuManager");

    // Handler for HelloWorld command
    function handleHelloWorld() {
        window.alert("Hello, world!");
    }

    // Add a HelloWorld command
    var CMD_HELLOWORLD = "tools.helloworld";
    CommandManager.register("Hello World", CMD_HELLOWORLD, handleHelloWorld);

    // Add HellWorld menu item (Tools > Hello World)
    var menu = MenuManager.getMenu(Commands.TOOLS);
    menu.addMenuItem(CMD_HELLOWORLD);
});
```

## Execute and Debug

If you finished editing `main.js`, then just restart StarUML. However, restarting whenever you modified codes is very tedious. So, just reload by pressing `Ctrl+R` (`Cmd+R` for Mac) or selecting `Debug > Reload` menu item.

## 


## Accessing Metadata

* Repository.select
* ProjectManager.getProject()
* ...

## Extending Menu

* add menu, add menu item
* create context menu, add context menu, add context menu item

## Extending User Interfaces

* Using Dialogs
* Using Bottom Panel


## Defining Your-own Modeling

...

## Defining Preferences

* define preferences.js

## Distributing your extension

* upload to extension registry.