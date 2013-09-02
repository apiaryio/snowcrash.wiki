`vnd.apiblueprint.ast` is the base media type for API Blueprint AST. An API Blueprint AST containing raw Markdown descriptions has the `.raw` suffix. A version with Markdown descriptions rendered into HTML has the `.html` suffix.

## Serialization in Snow Crash
The `snowcrash` command-line tool supports serialization of [API Blueprint AST](https://github.com/apiaryio/snowcrash/blob/master/src/Blueprint.h) via the `--format` option into following media types:

+ `vnd.apiblueprint.ast.raw+json; version=1.0`
+ `vnd.apiblueprint.ast.raw+yaml; version=1.0`

### JSON Serialization
`vnd.apiblueprint.ast.raw+json; version=1.0`

```json
{
  "_version": "<AST version>",
  "metadata": {
    "<key>": {
      "value": "<value>"
    }
  },
  "name": "<API name>",
  "description": "<API description>",
  "resourceGroups": [
    {
      "name": "<resource group name>",
      "description": "<resource group description>",
      "resources": [
        {
          "name": "<resource name>",
          "description": "<resource description>",
          "uriTemplate": "<resource URI template>",
          "model": {
            "name": "<resource model name>",
            "description": "<resource model description>",
            "headers": {
              "<header>": {
                "value": "<header value>"
              }
            },
            "body": "<resource model body>",
            "schema": "<resource model schema>"
          },
          "parameters": {
            "<parameter>": {
              "description": "<description>",
              "type": "<type>",
              "required": "<required parameter flag>",
              "default": "<default value>",
              "example": "<example value>",
              "values": [
                "<element>"
              ]
            }
          },
          "headers": {
            "<header>": {
              "value": "<header value>"
            }
          },
          "actions": [
            {
              "name": "<action name>",
              "description": "<action description>",
              "method": "<action HTTP request method>",
              "parameters": {
                "<parameter>": {
                  "description": "<description>",
                  "type": "<type>",
                  "required": "<required parameter flag>",
                  "default": "<default value>",
                  "example": "<example value>",
                  "values": [
                    "<element>"
                  ]
                }
              },
              "headers": {
                "<header>": {
                  "value": "<header value>"
                }
              },
              "transactions": [
                {
                  "name": "<transaction example name>",
                  "description": "<transaction example name>",
                  "requests": [
                    {
                      "name": "<request name>",
                      "description": "<request description>",
                      "headers": {
                        "<header>": {
                          "value": "<header value>"
                        }
                      },
                      "body": "<request body>",
                      "schema": "<request schema>"
                    }
                  ],
                  "responses": [
                    {
                      "name": "<response HTTP status code>",
                      "description": "<response description>",
                      "headers": {
                        "<header>": {
                          "value": "<header value>"
                        }
                      },
                      "body": "<response body>",
                      "schema": "<response schema>"
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

### YAML Serialization
`vnd.apiblueprint.ast.raw+yaml; version=1.0`

```yaml
_version: <AST version>

metadata:
  <key>:
    value: <value>

name: <API name>
description: <API description>

resourceGroups:
- name: <resource group name>
  description: <resource group description>

  resources:
  - name: <resource name>
    description: <resource description>
    uriTemplate: <resource URI template>

    model:
      name: <resource model name>
      description: <resource model description>

      headers:
        <header>:
          value: <header value>

      body: <resource model body>
      schema: <resource model schema>

    parameters:
      <parameter>:
        description: <description>
        type: <type>
        required: <required parameter flag>
        default: <default value>
        example: <example value>
        values:
          - <element>

    headers:
      <header>:
        value: <header value>

    actions:
    - name: <action name>
      description: <action description>
      method: <action HTTP request method>

      parameters:
        <parameter>:
          description: <description>
          type: <type>
          required: <required parameter flag>
          default: <default value>
          example: <example value>
          values:
            - <element>      

      headers:
        <header>:
          value: <header value>

      transactions:
      - name: <transaction example name>
        description: <transaction example name>

        requests:
        - name: <request name>
          description: <request description>

          headers:
            <header>:
              value: <header value>

          body: <request body>
          schema: <request schema>

        responses:
        - name: <response HTTP status code>
          description: <response description>

          headers:
            <header>:
              value: <header value>

          body: <response body>
          schema: <response schema>
```