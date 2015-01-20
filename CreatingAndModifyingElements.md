# Creating and Modifying Elements

## Creating elements

### Creating a model element

To create a model element, use __Factory__ module.

```javascript
var Factory = app.getModule("engine/Factory");
```

Call `createModel` function of __Factory__ with parameters.

Possible options
* `precondition`
* `modelInitializer`


```javascript
// Get a reference to top-level project
var Repository = app.getModule("core/Repository");
var project = Repository.select("@Project")[0];

// Create a UMLModel element as a child of project
var model1 = Factory.createModel("UMLModel", project);

// Create a UMLClass element as a child of the model
var class1 = Factory.createModel("UMLClass", model1);

// Create a UMLAttribute element and add to the field 'attributes' of the class
var attr1 = Factory.createModel("UMLAttribute", class1, 'attributes');

// Create a second UMLClass with options
var options = {
    modelInitializer: function (elem) {
        elem.name = "MyClass";
        elem.isAbstract = true;
    }
};
var class2 = Factory.createModel("UMLClass", model1, 'ownedElements', options);
```

You can see the created elements in __Explorer__ and undo and redo are available for each creation.

### Creating a diagram

Possible options
* `precondition`
* `diagramInitializer`

```javascript
// Get a reference to top-level project
var Repository = app.getModule("core/Repository");
var project = Repository.select("@Project")[0];

// Create a UMLModel element as a child of project
var model1 = Factory.createModel("UMLModel", project);

// Create a UMLClassDiagram as a child of the model
var diagram1 = Factory.createDiagram("UMLClassDiagram", model1);
```

### Creating a model element and a view element at once

Possible options
* `precondition`
* `modelInitializer`
* `viewInitializer`
* `x1`
* `y1`
* `x2`
* `y2`
* `containerView`

```javascript
// Create a UMLClass and UMLClassView
var class1 = Factory.createModelAndView("UMLClass", diagram1._parent, diagram1, { x1: 300, y1: 300, x2: 400, y2: 400 });
```

### Creating a view element of an existing model element

