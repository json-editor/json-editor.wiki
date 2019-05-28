This example shows how to add `optgroup` tags to select lists (enum) by prefixing enum value with `###`.

## Schema example
````json
{
  "title": "Animal",
  "type": "object",
  "properties": {
    "animal": {
      "type": "string",
      "enum": [
        "###Theropods", "tyran", "velo", "deino",
        "###Sauropods", "diplo", "salt", "apat"
      ],
      "default": "tyran"
    }
  }
}
````
## JavaScript code
````javascript
// Convert "select" list "option" tags with value prefixed by ### into "optgroup" tags
var setOptGroups = function() {

  // Get array of editor keys where input_type = "select" and attribute "optgrup" not set
  var selectEditorKeys = Object.keys(jseditor.editors).filter(function(ed) {
    return jseditor.editors[ed].input_type === "select" && !jseditor.editors[ed].input.getAttribute('optgroup');
  });

  selectEditorKeys.forEach(function(key) {

    // Prevent the function from selecting the same element again
    jseditor.editors[key].input.setAttribute('optgroup', 1);

    // Get option tags prefixed with ### chars
    var opt = Array.from(jseditor.editors[key].input.querySelectorAll('option[value^="###"]'));

    opt.forEach(function(tag) {
      var oGroup = document.createElement('optgroup');
      oGroup.label = tag.value.replace(/^###/g, "");
      tag.parentNode.insertBefore(oGroup, tag.nextSibling);
      //tag.parentNode.removeChild(tag); // Delete prefixed option tag
      tag.style.display = "none"; // Hide prefixed option tag
    });

  });

}

jseditor.on('ready', function() {
  setOptGroups();
});
````