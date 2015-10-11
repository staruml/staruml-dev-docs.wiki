# Defining Preferences

In this chapter, we're going to learn how to define preferences. When you developing your own extensions, you may want to allow users to make preferred settings.

To define your own preferences, use __PreferenceManager__ module.

```javascript
var PreferenceManager = app.getModule("core/PreferenceManager");
```

## Defining preference schema

Before we get in detail, it's better to take a look at an example. Following is a part of preference schema of [Java extension](https://github.com/staruml/Java).

```javascript
var preferenceId = "java";

var javaPreferences = {
    "java.gen": {
        text: "Java Code Generation",
        type: "Section"
    },
    ...
    "java.gen.useTab": {
        text: "Use Tab",
        description: "Use Tab for indentation instead of spaces.",
        type: "Check",
        default: false
    },
    "java.gen.indentSpaces": {
        text: "Indent Spaces",
        description: "Number of spaces for indentation.",
        type: "Number",
        default: 4
    },
    ...
};

...

PreferenceManager.register(preferenceId, "Java", javaPreferences);
```

As shown in the above example, a preference schema have a _unique ID_ and a set of _preference items_. You can register a preference schema by `PreferenceManager.register` function with the unique ID, name to shown in __Preference Dialog__, and a JavaScript object defining preference items.

A preference item have the following properties.

* `key` : Unique identifier of preference item. It should be unique in all of the preference schemas.
* `text` : Name of preference item. This will be shown in __Preference Dialog__ instead of `key`.
* `description` : Short description of preference item.
* `type` : Type of preference item.
* `default` : Default value of preference item.
* `width` : Width of widget for preference item in __Preference Dialog__. 
* `options` : Options for `Combo` or `Dropdown` preference items.



Types of preference item.

* Section
* String
* Check
* Number
* Combo
* Dropdown
* Color


## Reading preference values


## Writing preference values

