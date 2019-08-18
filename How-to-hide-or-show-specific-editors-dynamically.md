with the options of specific editor elements some key value pairs can be stored in JSON without the possibility to alter the values by the user in the Graphical User Interface (GUI) of the JSON editor. 

## Difference between Collapse instead of Hide/Show
JSON editor is organised like a tree of editors in which every tree node is represented by an editor for a specific element (string, number, boolean, array, hash, ...).
* Collapse shows/hides a specific editor with all sub-editor, but collapse does not hide the editor title and the collapse button,... of the editor in tree. 
* Hide/Show should hide even the title and the collapse buttons.

## Application of hide() show() methods for Editors
In a mobile application is makes sense to show just parts of the whole JSON editor (i.e. parts of the tree of editors). You can treat parts of the editor as pages of a mobile application or even desktop application. The whole JSON editor handles the whole JSON. Assume we use a [Hamburger Menu](https://niebert.github.io/hamburger_menu_app) and call a method from the JSON editor from the menu items. E.g. a click on the menu item  `Settings` calls a script that
* shows the `root.settings` part of the JSON editor and 
* hides the `root.data` part of the JSON editor.
A click on the menu item  `Data` calls another script that
* shows the `root.data` part of the JSON editor and 
* hides the `root.settings` part of the JSON editor.
Hiding and showing editor support users of [WebApps](https://en.wikiversity.org/wiki/WebApps_with_LocalStorage_and_AppCache) to get just the selected part of the JSON editor. 

## API Definition for Show/Hide Method
First we analyse the existing syntax for instances of the JSON editors. We look at the method `disable()` that is available of the each editor tree nodes (i.e. root node is the entire editor or subeditors with a specific ID e.g. `root.location`): 
```javascript
// Disable entire form
editor.disable();

// Disable part of the form
editor.getEditor('root.location').disable();

// Enable entire form
editor.enable();

// Enable part of the form
editor.getEditor('root.location').enable();

// Check if form is currently enabled
if(editor.isEnabled()) alert("It's editable!");
```
To in line with existing syntax for instances of editors we apply that for the hiding editors
```javascript

// Hide entire form
editor.hide();

// hide the JSON editor with the id 'root.name'
editor.getEditor('root.name').hide();

// show the JSON editor with the id 'root.name'
editor.getEditor('root.name').show();

// Hide part of the form
editor.getEditor('root.location').disable();

// Show entire form
editor.show();

// Show part of the form and then disable() editor
var ed = editor.getEditor('root.location');
ed.show();
ed.disable();

// Check if form is currently hidden
if(editor.isHidden()) alert("Editor is hidden!");

```

## Implementation
If you want to have the `hide()` and `show()` feature/methods for your fork, analyse the [definition of the abstract editor class](https://github.com/json-editor/json-editor/blob/master/src/editor.js) in `src/editor.js`. All other editors extend this [definition of an abstract editor](https://github.com/json-editor/json-editor/blob/master/src/editor.js). Other editors extend the abstract editors and a editor for a specific purpose (e.g. dates) inherit all methods from the basic editor. Specific JSON editors that are use for in the tree node e.g. for arrays, numbers, strings, colors, dates, ... inherit these methods.

### Analyse the API Definition for enable()/disable()
The methods for `disable()` and `enable()` of the JSON editors in the editor tree are defined in [`src/editor.js`](https://github.com/json-editor/json-editor/blob/master/src/editor.js) (see line 520 ff.).  The file defines the [`Abstract JSON Editor`](https://github.com/json-editor/json-editor/blob/master/src/editor.js) from which all generated editors for specific data types inherit the attributes and method (e.g. date, string, array, number, boolean,...). The methods are defined for `disable()` and `enable()` the with the following code: 
```javascript
   enable: function() {
    this.disabled = false;
  },
  disable: function() {
    this.disabled = true;
  },
  isEnabled: function() {
    return !this.disabled;
  },
  
```
Application of this syntax to the methods `hide()`, `show()` and `isHidden()` should be added in your `json-editor` fork in the Abstract JSON Editor `src/editor.js`, with the follwing methods header. 

```javascript
  show: function() {
    this.hidden = false;
    // show the DOM div-tag for the editor e.g. with JQuery
  },
  hide: function() {
    this.hidden = true;
    // hide the DOM div-tag for the editor e.g. with JQuery
  },
  isHidden: function() {
    return this.hidden;
  },
  
```
Hiding and showing DOM elements is dependent on the used library. If you use `JQuery` use the appropriate `hide()` `show()` methods of JQuery.

### DOM Elements of JSON Editor
Editor in the DOM tree are representation as `DIV` elements. The `DIV` element has attributes (key-value pairs), that indicate the holder of subeditors. The attributes show the JSON schema path and data type of the content. 
Assume we have data in JSON that looks like this:
```json
{
   "name":{
     "first": "Jeremy",
      "last": "Dorn"
   },
   "age": 25
} 
``` 
The key/value pair for the firstname `first` is of data schema type `string`. The schema path to the data is `root.name.first`. According to the structure of the data the `DIV` holder for the `firstname` editor looks like this:
```html
<div data-schematype="string" data-schemapath="root.name.first">
   ...
</div>
```  
### Access to Editors in the DOM
If we want to access this editor in the DOM we can use the following options without altering the current code of the JSON Editor. With the following code you get all editors with the `data-schemapath="root.name.first"`. It can be more than one, if you have more instances of the JSON editor created in your DOM.  
```javascript
var ed_array = document.querySelectorAll("selector[data-schemapath='root.name.first']");
```
If you use JQuery in your project you can select the editors with:
```javascript
var ed_array = $('[data-schemapath="root.name.first"]'); 
```
If you have just one JSON editor in your DOM, then you can use `querySelector()` instead of `querySelectorAll()`:
```javascript
var ed = document.querySelector("selector[data-schemapath='root.name.first']");
```
If you do not use the library `JQuery` you can hide the editors by 
```javascript
function showNode(pNode,pDisplay) {
	var vDisplay = pDisplay || "inline";
	if (pNode) {
		pNode.style.display = vDisplay;
		//pNode.style.display = "inline"; // "block"
		pNode.style.visibility = "visible";
	};
};
var ed = document.querySelector("selector[data-schemapath='root.name.first']");
showNode(ed,"block");
```
The same with `JQuery`:
```javascript
var ed_array = $('[data-schemapath="root.name.first"]'); 
for (var i=0;i< ed_array.length;i++) {
   ed_array[i].hide();
}
```
## Git-Clone, Fork and Pull Request
The modification can be performed in 2 different ways:

### Git Clone
* `git clone https://github.com/json-editor/json-editor.git` 
* `npm install`
* Modify the file `src/editor.js` according to your needs.
* build the `json-editor` with `npm run build` and test the `hide()` `show()` methods for specific editor elements.

### Fork
* Login with your GitHub account,
* fork the library with `fork`-Button in [`https://github.com/json-editor/json-editor`](https://github.com/json-editor/json-editor).
* clone your fork locally with `git clone https://github.com/myuser/json-editor.git` 
* Modify the file `src/editor.js` according to your needs.
* Commit all changes to your remote repository of your fork of the `json-editor`

### Pull Request
After testing your might regard this feature as helpful for other, you might consider a Pull Request so that this features are added to the standard repository. 
