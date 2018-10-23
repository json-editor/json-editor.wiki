You don't need to apply classes in order to restyle the form. You can use the "**data-schemapath**" attribute to select the various parts.

Let's take an example schema:
````javascript
{
  "title": "Person",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "First and Last name",
      "minLength": 4
    }
  }
}
````
When this schema is viewed in the browser, the container element for the "name" field will have the "**data-schemapath**" set to "root.name". With this as the base, you can style the various elements of the editor field to your likings.

Example CSS:
````css
/* Changing the background of the inputfield */
[data-schemapath='root.name'] input {
  background: purple;
}
````
Another option is to create a custom [theme](https://github.com/json-editor/json-editor/wiki#theme-srcthemejs). That way you have full control over all the output.