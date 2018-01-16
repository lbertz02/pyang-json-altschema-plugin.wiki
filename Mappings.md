This page represents work for mapping the concepts used in YANG to JSON schema and Swagger.  If there is a distinct difference in the end result of the mappings between YANG => JSON schema and YANG => Swagger it will be called out.

# Built-In Types

# Derived Types (typedef)
The type definition is intended to be reused.  In JSON Schema, the "definitions" sub-schema provides support for reusable schema elements.  As type definitions _may_ be used by Choices and Grouping statements, they are placed as before them in the schema document.

Type definitions will be placed under the schema path "#/definitions/type-definitions/definitions".

When type definitions are used the label of the attribute using the type definition _may_ be different than the name of the type definition.

The use of the type defintion "foo" in attribute "a" would appear as follows:

Schema:

`{
 "definitions" : {
      "type-definitions" : {
             "definitions" : {
                  "foo" : { "type" : "integer" }
             }
      }
  },
  "type" : "object",
   "properties" : {
       "datum" : { "$ref" : "#/definitions/type-definitions/definitions/foo" }
   }
}`

Example:

`{
    "datum" : 91
}`

`"a" : { "$ref" : "#/definitions/type-definitions/definitions/foo" }` 

# Reusable Node Groups (grouping)
Like type definitions, grouping statements will reside under a definitions.  The path "#/definitions/groupings/definitions" is used.



# Choices

# Extending Data Models (augment)

# Operation Definitions

# Notification Definitions
