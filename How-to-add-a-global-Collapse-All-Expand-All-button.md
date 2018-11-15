This example code will create a "Collapse All/Expand All" button and place it just after the root element header.

The button is created using the theme and icons defined in the options and will toggle the collapsed state of all array or object editors when clicked.

````javascript
var editor = new JSONEditor(element, options);

editor.on('ready',function() {

  // Create buttom and insert it after the root header
  var button = editor.root.getButton('Collapse All','collapse','Collapse All');
  button.value = '1';
  var button_holder = editor.root.theme.getHeaderButtonHolder();
  button_holder.appendChild(button);
  editor.root.header.parentNode.insertBefore(button_holder, editor.root.header.nextSibling);

  button.addEventListener('click', function(e) {

    e.preventDefault();
    e.stopPropagation();

    // Toggle the value on the button
    this.value = this.value == '1' ? '0' : '1';

    // Change the text/icon on the button
    if (this.value == '1') {
      // Expand
      editor.root.setButtonText(this,'Collapse All','collapse','Collapse All');
    }
    else {
      // Collapse
      editor.root.setButtonText(this,'Expand All','expand','Expand All');
    }

    // Loop through all editors
    for (var key in editor.editors) {
      if (editor.editors.hasOwnProperty(key)) {
        var ed = editor.editors[key];
        if (['array', 'object'].indexOf(ed.schema.type) !== -1 && ed.editor_holder) {
          if (this.value == '1') {
            // Expand
            ed.editor_holder.style.display = '';
            ed.collapsed = false;
            ed.setButtonText(ed.toggle_button,'','collapse',ed.translate('button_collapse'));
          }
          else {
            // Collapse
            ed.editor_holder.style.display = 'none';
            ed.collapsed = true;
            ed.setButtonText(ed.toggle_button,'','expand',ed.translate('button_expand'));
          }
        }
      }
    }

  },false);

});
````