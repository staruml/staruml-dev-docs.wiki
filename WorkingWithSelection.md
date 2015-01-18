# Working with Selection

In this chapter, we're going to learn how to get selected elements, enforce to select elements, and do something by listening selection changed events.

## Getting selected elements

Users can select elements in a diagram or in __Explorer__. Sometimes we may need to access only the selected elements. To get selected elements we need __SelectionManager__ module.

```javascript
var SelectionManager = app.getModule('engine/SelectionManager');
```

Before to get detail, we need to distinguish between __selected views__ and __selected models__. If you select the __Book__ class in a diagram, then there are a selected view (`UMLClassView`) and a selected model (`UMLClass`). If you select the __Author__ class in __Explorer__, then there is a selected model (`UMLClass`) and no selected views.

We can access to selected elements using __SelectionManager__ as following:

```javascript
var selectedViews = SelectionManager.getSelectedViews();
var selectedModels = SelectionManager.getSelectedModels();
var selected = SelectionManager.getSelected(); // === selectedModels[0]
```

## Enforce to select particular elements

> TODO...

## Listening selection changed event

> TODO...
