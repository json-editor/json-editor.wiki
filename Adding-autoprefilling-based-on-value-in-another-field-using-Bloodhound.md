This example shows how to add autofill of field, based on the value of another field, using "onWatch" event and Twitter Bloodhound plugin.

The example uses the Danish Roadname API (because it doesn't require any authentication 😄), but you can use whatever API you like (See the [documentation](https://github.com/corejavascript/typeahead.js) for Typeahead/Bloodhound)


### First, you will need to add these 2 javascript libraries to your setup
jQuery - [jquery.min.js](https://cdnjs.com/libraries/jquery/)<br>
Typeahead + Bloodhound - [typeahead.bundle.min.js](https://cdnjs.com/libraries/corejs-typeahead/)

### The JavaScript code sets up the Bloodhound engine and JSON-Editor watcher event.
````javascript
  var zipEngine = new Bloodhound({
    datumTokenizer: Bloodhound.tokenizers.obj.whitespace("navn"),
    queryTokenizer: Bloodhound.tokenizers.whitespace,
    remote: {
      url: "https://dawa.aws.dk/postnumre/%QUERY",
      wildcard: "%QUERY",
      cache: true
    }
  });
  zipEngine.clearPrefetchCache();
  zipEngine.clearRemoteCache();
  zipEngine.initialize();

  var options = {
    "theme": "bootstrap3",
    "template": "handlebars",
    "iconlib": "bootstrap3",
    "schema": {
      "title": "Watch/Prefill Example",
      "type": "object",
      "properties": {
        "address": {
          "type": "object",
          "title": "Address",
          "format": "grid",
          "options": {
            "disable_collapse": true,
            "disable_edit_json": true,
            "disable_properties": true,
            "grid_columns": 6
          },
          "properties": {
            "street": {
              "type": "string",
              "title": "Street",
              "options": {
                "required": true,
                "grid_columns": 12
              }
            },
            "zip": {
              "type": "number",
              "title": "Zipcode",
              "options": {
                "required": true,
                "grid_columns": 4
              }
            },
            "city": {
              "type": "string",
              "title": "City",
              "options": {
                "required": true,
                "grid_columns": 8
              }
            }
          }
        }
      }
    }
  };


  var element = document.getElementById('form');
  var editor = new JSONEditor(element, options);

  // Watch for changes in the "zip" field
  editor.watch('root.zip',function() {
    // Get value from "zip" field
    var zipValue = editor.getEditor('root.zip').getValue();
    // If zipvalue a 4 digit number?
    if (/\d{4}/.test(zipValue)) {
      // Do an AJAX lookup using Bloodhound engine
      zipEngine.search(zipValue, null, function(res) {
        if (res.length) {
          // Set the value of "city" field to the returned value
          editor.getEditor('root.city').setValue(res[2]);
        }
      });
    }
  });
````

Once you have done the above, try typing a 4 digit zip code like 2100, 2200 etc. (Danish road name API is used in example).
If everything works, you should see the city field being auto-filled once the zip field loses focus.