It is possible to override the existing functionality of the editors. (_Only works if you use the UN-MINIFIED version of the library._)

Example of overriding the ``getValue`` function of the select editor, so it returns a blank value instead of "undefined" if no item is selected.

````javascript
JSONEditor.defaults.editors.select.prototype.getValue = function() {
  if (!this.dependenciesFulfilled) return undefined;
  return (typeof this.value === 'undefined') ? '' : this.typecast(this.value);
};
````

Here's another example of overriding the ``sanitize`` function of the integer editor, so instead of clearing invalid values in the input field it will retain the value.

````javascript
JSONEditor.defaults.editors.integer.prototype.sanitize = function(value) {
  return value;
};
````

Note that of course you can also override functions in AbstractEditor and AbstractTheme, but be sure to ensure they themselves are not replaced in other derived editors.  It's a simple way of testing simple changes without needing to rebuild or have a build environment.

Example:

````javascript
this.JSONEditor.AbstractEditor.prototype.getNumColumns = function() {
  return 13;
}
````
