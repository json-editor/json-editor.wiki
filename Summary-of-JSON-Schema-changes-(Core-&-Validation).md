### JSON Schema [6](https://json-schema.org/draft-06/json-schema-release-notes.html)
* "id"replaced by "$id"; "$id" replaces "id"
* "$ref" only allowed where a schema is expected
* "exclusiveMinimum" and "exclusiveMaximum" changed from a boolean to a number
* booleans as schemas, i.e., `true` is equivalent to `{}`, `false` is equivalent to `{"not": {}}`
* [~"propertyNames"~](https://github.com/json-editor/json-editor/issues/811)
* [~"contains"~](https://github.com/json-editor/json-editor/pull/1337)
* [~"const"~](https://github.com/json-editor/json-editor/pull/930)
* "required" allows an empty array
* "dependencies" allows an empty array for property dependencies
* "format": "uri-reference", "uri-template", "json-pointer"
* "examples"

### JSON Schema [7](https://json-schema.org/draft-07/json-schema-release-notes.html)
* "$comment"
* [~"if", "then", "else"~](https://github.com/json-editor/json-editor/pull/1336)
* "readOnly"
* "writeOnly"
* "contentMediaType"
* "contentEncoding"
* more formats: "iri", "iri-reference", "uri-template", "idn-email", "idn-hostname", "relative-json-pointer", "regex", "date", "time"

### JSON Schema [2019-09](https://json-schema.org/draft/2019-09/release-notes.html)
* by default, format is no longer an assertion.
* $anchor
* $defs (renamed from definitions)
* $id - only URI-references without fragments are allowed
* $recursiveAnchor and $recursiveRef
* $ref- other keywords are now allowed alongside of it
* $vocabulary
* dependentSchemas (split from dependencies)
* unevaluatedItems
* unevaluatedProperties
* dependentRequired (split from dependencies)
* [~maxContains and minContains~](https://github.com/json-editor/json-editor/pull/1337)
* more formats: "duration", "uuid"
* contentSchema
* deprecated

### JSON Schema [2020-12](https://json-schema.org/specification.html)
* $dynamicAnchor and $dynamicRef
* prefixItems
* validation output formats:
    * "flag", "basic", "detailed", or "verbose";
    * "valid", "errors", "annotations"
    * keywordLocation, absoluteKeywordLocation, instanceLocation
* format: date-time, email, idn-email