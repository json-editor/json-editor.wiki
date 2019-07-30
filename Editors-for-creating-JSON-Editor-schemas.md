You can use the following Schema Creators to help you create your schema.

## [Create a JSON Editor](https://niehausbert.gitlab.io/JSON2Schema) in 5 minutes for your JSON
* Select a JSON of your choice. If your JSON contains an array, then each array should contain only a **single** element. 
```json
{
   "players":[
      {
         "first": "Peter",
         "last": "Miller",
         "age": 35
      } 
   ],
   "colorshirt": "#440000" 

} 
```
If the array contains more than one element, all elements are treated as `oneOf` element in the JSON schema.
```json
{
   "players":[
      {
         "firstname": "Peter",
         "lastname": "Miller",
         "age": 35
      },
      {
         "name": "Peter Miller",
         "email": "noname@example.com"
      }  
   ],
   "colorshirt": "#440000" 

} 
```
  The `oneOf` element in the JSON provides the feature in the JSON editor, that
* start https://niehausbert.gitlab.io/JSON2Schema in your browser and copy your JSON into the editor **JSON Input**
* press button **create JSON Schema** and change the label and descriptions for the input data. Save the JSON schema by presing the **export JSON Schema** button.
* press the **create JSON Editor** to see how your JSON editor will look like.
* under the JSON Editor you will find an export button. Save `jsoneditor_app.zip` by pressing the **Export JSON Editor** button. 
* see https://www.gitlab.com/niehausbert/JSON2Schema for further details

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
