# Accessing Metadata

In this chapter, we're going to learn how to access metadata. Before you read this chapter, you need to have clear understanding of the difference between software model and diagram as well as model elements and view elements. If you don't know about this, please read [this](http://docs.staruml.io/en/latest/basic-concepts.html) first.

In the following sections, we will use an example software model as shown in the below figure. Actual model file can be obtained from here: https://github.com/staruml/staruml-dev-docs/blob/master/samples/Book.mdj. There are two classes __Book__ and __Author__ and a association __wrote__ connecting between the two classes. In addition, there is a diagram named __Main__ which containing three view elements, each corresponds to __Book__, __Author__, __wrote__ respectively. All these elements and a diagram are contained by a model named __Model__ which is also contained by the top-level project element named __Book Sample__.

![Book Sample](https://github.com/staruml/staruml-dev-docs/blob/master/images/Book-sample.png?raw=true)

## Get a top-level project

First we will access to the top-level project element. To do this, we need to load __ProjectManager__ module. Note that all Javascript code examples can be executed in console (select __Debug > Show DevTools__ and then click __Console__ tab).

```javascript
var ProjectManager = app.getModule('engine/ProjectManager');
```

And then, get a reference to the top-level project element and print in console.

```javascript
var project = ProjectManager.getProject();
console.log(project);
```

You will see the project element in the console like as follow:

```
Project {
  _id: "..."
  _parent: null
  author: ""
  company: ""
  copyright: ""
  documentation: ""
  name: "Book Sample"
  ownedElements: Array[1]
  tags: Array[0]
  version: ""
  ...
}
```

The obtained element is just a Javascript object, so you can access to any fields such as `project.name` or `project.ownedElements[0]`.

## Inspect elements

요소를 console.log에 찍어서 살펴라.

## Query elements

Repository.select() 로 쿼리를 날려라.

## Selected elements

선택된 뷰 요소와 모델 요소를 가져와라.

