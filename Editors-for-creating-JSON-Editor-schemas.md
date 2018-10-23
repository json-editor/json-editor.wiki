You can use the following Schema Creators to help you create your schema.

## [JSON2Schema](https://niebert.github.io/JSON2Schema/) by [niebert](https://github.com/niebert)

The tool ___json2schema.html___ runs entirely in the browser and creates a JSON schema.
* You can start the JSON2Schema tool directly via [https://niebert.github.io/JSON2Schema](https://niebert.github.io/JSON2Schema) or
*  you can populate the JSON input via a [HTML form submission](https://niebert.github.io/json-editor-dorn/doc4json2schema.html) with the following HTML code in your website.
* [Download the JSON2Schema repository from GitHub](https://www.github.com/niebert/JSON2Schema) and try on your local computer (just HTML and Javascript)
```html
<form action="https://niebert.github.io/JSON2Schema/index.html" 
      method="get" target="_blank">
  <textarea name="jsoninput" rows="5" cols="85">
     {
        "name":"John Miller",
        "color":"#3412AB",
        "age": 35,
        "male": true
     }
  </textarea>
  <br>
  <input type="submit">
</form>
```
 
## [jsonSchemaCreator](http://json.bootsphp.com/jsonSchemaCreator/) by [wclssdn](https://github.com/wclssdn)
