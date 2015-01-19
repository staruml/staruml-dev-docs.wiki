# Global Variables

StarUML provides following global variables and default third-party libraries.

## Global Variables

* `app` : Application object.
* `appshell` : Application Shell. (StarUML uses [Brackets Shell](https://github.com/adobe/brackets-shell/)).
* `type` : Map for element classes.
* `meta` : Map for element meta-classes.

## Third-party Libraries

* `$` : [JQuery](http://jquery.com/).
* `require` : [RequireJS](http://requirejs.org/). (Do not use in your extensions, use `app.getModule` instead)
* `_` : [Underscore](http://underscorejs.org/).
* `Mustache` : [Mustache](https://github.com/janl/mustache.js).
* `PEG` : [PEG - Parser Generator for JavaScript](http://pegjs.org/).
* `CodeMirror` : [CodeMirror](http://codemirror.net/).
