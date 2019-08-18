with the options of specific editor elements some key value pairs can be stored in JSON without the possibility to alter the values by the user in the Graphical User Interface (GUI) of the JSON editor. 

## Difference between Collapse instead of Hide/Show
JSON editor is organised like a tree of editors in which every tree node is represented by an editor for a specific element (string, number, boolean, array, hash, ...).
* Collapse shows/hides a specific editor with all sub-editor, but collapse does not hide the editor title and the collapse button,... of the editor in tree. 
* Hide/Show should hide even the title and the collapse buttons,

## API Usage (not implemented yet)
```javascript
jsoneditor.getEditor('root.name').hide();
jsoneditor.getEditor('root.name').show();

```