# Creating and Modifying Elements

## Creating elements

### Creating a model element

To create a model element, use __Factory__ module.

```javascript
var Factory = app.getModule("engine/Factory");
```

Call `createModel` function of __Factory__ to create a model element with the following four parameters:

1. `id` : ID of Factory function. To see the full ID list, execute `Factory.getModelIds()`.
2. `parent` : A parent element where the created element to be contained.
3. `field` (optional) : Field name of the parent element (default is `ownedElements`).
4. `options` (optional) : An object containing the below options.
  * `modelInitializer` : A function to initialize the created model element.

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

// Create a UMLClass with options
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

Call `createDiagram` function of __Factory__ to create a diagram with the following three parameters:

1. `id` : ID of Factory function. To see the full ID list, execute `Factory.getDiagramIds()`.
2. `parent` : A parent element where the created diagram to be contained.
3. `options` (optional) : An object containing the below options.
  * `diagramInitializer` : A function to initialize the created diagram.

```javascript
// Get a reference to top-level project
var Repository = app.getModule("core/Repository");
var project = Repository.select("@Project")[0];

// Create a UMLModel element as a child of project
var model1 = Factory.createModel("UMLModel", project);

// Create a UMLClassDiagram as a child of the model
var diagram1 = Factory.createDiagram("UMLClassDiagram", model1);

// Create a UMLClassDiagram with options
var options = {
    diagramInitializer: function (dgm) {
        dgm.name = "MyDiagram";
        dgm.defaultDiagram = true;
    }
};
var diagram2 = Factory.createDiagram("UMLClassDiagram", model1, options);
```

### Creating a model element and a view element at once

Call `createModelAndView` function of __Factory__ to create a diagram with the following four parameters:

1. `id` : ID of Factory function. To see the full ID list, execute `Factory.getModelAndViewIds()`.
2. `parent` : A parent element where the created model element to be contained.
3. `diagram` : A diagram element where the created view element to be contained.
4. `options` (optional) : An object containing the below options.
  * `modelInitializer` : A function to initialize the created model element.
  * `viewInitializer` : A function to initialize the created view element.
  * `x1`, `y1`, `x2`, `y2` : Rectangle coordinate to initialize position and size of the created view element.
  * `tailView`, `headView` : 
  * `tailModel`, and `headModel` :
  * `containerView` : A view element where the created view element to be contained.

```javascript
// Create a UMLClass and UMLClassView
var class1 = Factory.createModelAndView("UMLClass", diagram1._parent, diagram1, { x1: 300, y1: 300, x2: 400, y2: 400 });
```

### Creating a view element of an existing model element
