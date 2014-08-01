The purpose of this document is to track the parser architecture refactor works on [#114](https://github.com/apiaryio/snowcrash/issues/114).

## Parser Architecture Refactor

The main interest are `***Parser.h` files with the exception of the `UriParser.h` file and the `parse()` route. Necessary Markdown-AST processing files were already refactored and are not included in this list.

The list is ordered in the way the work should be done (first to last):

- [x] `AssetParser.h`
- [x] `HeadersParser.h`
- [x] `PayloadParser.h`
- [x] `ParameterDefinitionParser.h`
- [x] `ParametersParser.h`
- [x] `ActionParser.h`
- [x] `ResourceParser.h`
- [x] `ResourceGroupParser.h`
- [x] `BlueprintParser.h`
- [x] `snowcrash.cc`

> Note: Section parsers are now solely a partial specifications of `SectionProcessor`.

### Test Refactor
Tests should be refactored alongside with the respective files mentioned above, as such they are not listed on this Wiki.

> Note: Tests should no longer construct Markdown AST, instead parse blueprint snippets using provided `SectionParserHelper::parse()`

## Verification

- [ ] Leak test
- [ ] Performance test
- [ ] Regression test

### Performance Check
Add benchmark results and analysis collected using the `perf` target on a representative collection of blueprints (e.g. blueprints listed at Apiary.io homepage)

### Leak Test 
Using the `perf` detect and fix any possible memory leaks. 

### Regression Test
In coordination with Protagonist – use pre and after refactor versions of protagonist to compare serialized outputs of parsing an input blueprint

### Old behaviours

These are not found in new snowcrash.

* [x] Response payload with a Content-Type in signature when referencing a model with a Content-Type in its signature result in 2 Content-Type headers.

    #### Given:

    ```
    # A [/a]
    + model (type)
        
            X

    ## GET 
    + response 200 (type)
        
        [A][]
    ```

    #### Actual (after-refactor):

    ```yaml
    OK.

    _version: 2.0
    metadata:
    name:
    description:
    resourceGroups:
    - name:
      description:
      resources:
      - name: "A"
        description:
        uriTemplate: "/a"
        model:
          name: "A"
          description:
          headers:
          - name: "Content-Type"
            value: "type"
          body: "X\n"
          schema:
        parameters:
        actions:
        - name:
          description:
          method: "GET"
          parameters:
          examples:
          - name:
            description:
            requests:
            responses:
            - name: "200"
              description:
              headers:
              - name: "Content-Type"
                value: "type"
              body: "X\n"
              schema:
    ```

    #### Expected (pre-refactor):

    ```yaml
    OK.

    _version: 2.0
    metadata:
    name:
    description:
    resourceGroups:
    - name:
      description:
      resources:
      - name: "A"
        description:
        uriTemplate: "/a"
        model:
          name: "A"
          description:
          headers:
          - name: "Content-Type"
            value: "type"
          body: "X\n"
          schema:
        parameters:
        actions:
        - name:
          description:
          method: "GET"
          parameters:
          examples:
          - name:
            description:
            requests:
            responses:
            - name: "200"
              description:
              headers:
              - name: "Content-Type"
                value: "type"
              - name: "Content-Type"
                value: "type"
              body: "X\n"
              schema:    
    ```

    #### Resolution:
    New behavior (actual) is OK and not considered a regression issue.

* [x] Recognize parameter when there is no description on its signature and remaining description is not a new node.


  #### Given: 

  ```
  # GET /{id}

  + Parameters
    + id (required, string)
      This is a description
  ```

  #### Actual: 

  ```json
  OK.
  warning: (5)  ignoring unrecognized block :28:24;56:22
  warning: (6)  No parameters defined in parameters section :13:65
  warning: (6)  action is missing a response :0:13
  warning: (1)  expected API name, e.g. '# <API Name>' :0:13

  {
    "_version": "2.0",
    "metadata": [],
    "name": "",
    "description": "",
    "resourceGroups": [
      {
        "name": "",
        "description": "",
        "resources": [
          {
            "name": "",
            "description": "",
            "uriTemplate": "/{id}",
            "model": {},
            "parameters": [],
            "actions": [
              {
                "name": "",
                "description": "",
                "method": "GET",
                "parameters": [],
                "examples": []
              }
            ]
          }
        ]
      }
    ]
  }
  ```

  #### Expected: 

  ```json
  {
      "_version": "2.0",
      "metadata": [],
      "name": "",
      "description": "",
      "resourceGroups": [
          {
              "name": "",
              "description": "",
              "resources": [
                  {
                      "name": "",
                      "description": "",
                      "uriTemplate": "/{id}",
                      "model": {},
                      "parameters": [],
                      "actions": [
                          {
                              "name": "",
                              "description": "",
                              "method": "GET",
                              "parameters": [
                                  {
                                      "name": "id",
                                      "description": "\nThis is a description\n\n",
                                      "type": "string",
                                      "required": true,
                                      "default": "",
                                      "example": "",
                                      "values": []
                                  }
                              ],
                              "examples": []
                          }
                      ]
                  }
              ]
          }
      ]
  }
  ```

* [x] Unexpected nodes with keywords do not stop the parsing. (Also, having `model` in list item sentence makes it a `ModelSectionType`).
* [x] Metadata can be distributed among any number of paragraph nodes.


  #### Given:

  ```
  meta1: 1

  meta2: 2

  # API 
  Lorem Ipsum
  ```

  #### Actual:

  ```json
  OK.
  warning: (1)  expected API name, e.g. '# <API Name>' :0:10

  {
    "_version": "2.0",
    "metadata": [
      {
        "name": "meta1",
        "value": "1"
      }
    ],
    "name": "",
    "description": "meta2: 2\n\n# API \n\nLorem Ipsum\n",
    "resourceGroups": []
  }
  ```

  #### Expected: 

  ```json
  {
      "_version": "2.0",
      "metadata": [
          {
              "name": "meta1",
              "value": "1"
          },
          {
              "name": "meta2",
              "value": "2"
          }
      ],
      "name": "",
      "description": "# API \nLorem Ipsum\n",
      "resourceGroups": []
  }
  ```

* [ ] Wrong indentation for transaction examples in actions is taken care of _[ex](https://app.apiary.io/sandbox22/editor)

  #### Given:

  ```
  # API
  ## GET /a

  + Request

      + Headers

              Accept: application/json

      + Response 202 (application/json)

              A

      + Response 200 (application/json)

          + Body

                  B
  ```

  #### Actual:

  ```json
  OK.
  warning: (6)  action is missing a response for a request :6:11

  {
    "_version": "2.0",
    "metadata": [],
    "name": "API",
    "description": "",
    "resourceGroups": [
      {
        "name": "",
        "description": "",
        "resources": [
          {
            "name": "",
            "description": "",
            "uriTemplate": "/a",
            "model": {},
            "parameters": [],
            "actions": [
              {
                "name": "",
                "description": "",
                "method": "GET",
                "parameters": [],
                "examples": [
                  {
                    "name": "",
                    "description": "",
                    "requests": [
                      {
                        "name": "",
                        "description": "",
                        "headers": [
                          {
                            "name": "Accept",
                            "value": "application/json"
                          }
                        ],
                        "body": "",
                        "schema": ""
                      }
                    ],
                    "responses": []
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

  Expected: 

  ```json
  {
      "_version": "2.0",
      "metadata": [],
      "name": "API",
      "description": "",
      "resourceGroups": [
          {
              "name": "",
              "description": "",
              "resources": [
                  {
                      "name": "",
                      "description": "",
                      "uriTemplate": "/a",
                      "model": {},
                      "parameters": [],
                      "actions": [
                          {
                              "name": "",
                              "description": "",
                              "method": "GET",
                              "parameters": [],
                              "examples": [
                                  {
                                      "name": "",
                                      "description": "",
                                      "requests": [
                                          {
                                              "name": "",
                                              "description": "",
                                              "headers": [
                                                  {
                                                      "name": "Accept",
                                                      "value": "application/json"
                                                  }
                                              ],
                                              "body": "",
                                              "schema": ""
                                          }
                                      ],
                                      "responses": [
                                          {
                                              "name": "202",
                                              "description": "",
                                              "headers": [
                                                  {
                                                      "name": "Content-Type",
                                                      "value": "application/json"
                                                  }
                                              ],
                                              "body": "A\n",
                                              "schema": ""
                                          },
                                          {
                                              "name": "200",
                                              "description": "",
                                              "headers": [
                                                  {
                                                      "name": "Content-Type",
                                                      "value": "application/json"
                                                  }
                                              ],
                                              "body": "B\n",
                                              "schema": ""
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

  #### Resolution:

  Leave the actual behavior. Create a new issue for not warning about ingoring excessively nested responses.

### New behaviours

These are not found in old snowcrash

* [x] When a symbol is referenced in a Payload, parser warns them if it's not indented by 8 spaces. (**BUG**)

  #### Given

  ```
  # Posts [/posts]
  + Model (application/json)

          {...}

  ## List [GET]

  + Response 200

      [Posts][]
  ```

  #### Actual
  
  ```json
  OK.
  warning: (10)  response is expected to be a pre-formatted code block, every of its line indented by exactly 4 spaces or 1 tabs :0:0
  warning: (1)  expected API name, e.g. '# <API Name>' :0:17

  {
    "_version": "2.0",
    "metadata": [],
    "name": "",
    "description": "",
    "resourceGroups": [
      {
        "name": "",
        "description": "",
        "resources": [
          {
            "name": "Posts",
            "description": "",
            "uriTemplate": "/posts",
            "model": {
              "name": "Posts",
              "description": "",
              "headers": [
                {
                  "name": "Content-Type",
                  "value": "application/json"
                }
              ],
              "body": "{...}\n",
              "schema": ""
            },
            "parameters": [],
            "actions": [
              {
                "name": "List",
                "description": "",
                "method": "GET",
                "parameters": [],
                "examples": [
                  {
                    "name": "",
                    "description": "",
                    "requests": [],
                    "responses": [
                      {
                        "name": "200",
                        "description": "",
                        "headers": [
                          {
                            "name": "Content-Type",
                            "value": "application/json"
                          }
                        ],
                        "body": "{...}\n",
                        "schema": ""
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

  #### Expected

  ```json
  {
      "_version": "2.0",
      "metadata": [],
      "name": "",
      "description": "",
      "resourceGroups": [
          {
              "name": "",
              "description": "",
              "resources": [
                  {
                      "name": "Posts",
                      "description": "",
                      "uriTemplate": "/posts",
                      "model": {
                          "name": "Posts",
                          "description": "",
                          "headers": [
                              {
                                  "name": "Content-Type",
                                  "value": "application/json"
                              }
                          ],
                          "body": "{...}\n",
                          "schema": ""
                      },
                      "parameters": [],
                      "actions": [
                          {
                              "name": "List",
                              "description": "",
                              "method": "GET",
                              "parameters": [],
                              "examples": [
                                  {
                                      "name": "",
                                      "description": "",
                                      "requests": [],
                                      "responses": [
                                          {
                                              "name": "200",
                                              "description": "",
                                              "headers": [
                                                  {
                                                      "name": "Content-Type",
                                                      "value": "application/json"
                                                  }
                                              ],
                                              "body": "{...}\n",
                                              "schema": ""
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

  #### Resolution:

  - when indented by 8 (code block) spaces a reference is parsed as an asset
  - when indented by 4 spaces (pragraph) explode the reference


* [x] Add parameter description when no description on its signature and remaining description is not a new node _[ex](https://app.apiary.io/sandbox17/editor)_

  #### Given

  ```
  # sandbox

  ## GET /vehicles/{id}/command/sun_roof_control?state={state}

  Controls the car's panoramic roof, if installed.

  + Parameters

      + id (number) ... The ID number of the car
      + state (string)
          This description is not shown in AST
          + Values
              + `open`
              + `close`
              + `comfort`
              + `vent`

  + Response 200
  ```

  TODO:



* [x] Allows parameter default value to have `...` _[ex](https://app.apiary.io/sandbox20/editor)_


  #### Given

  ```
  FORMAT: 1A
  HOST: http://www.google.com

  # sandbox

  ## GET /vehicles/{id}/command/sun_roof_control?state={state}

  Controls the car's panoramic roof, if installed.

  + Parameters

      + state (required, string) ... State of the roof
      + id (required, string, `wejude77...`) ... The ID number of the car

  + Response 200
  ```

  TODO:

* [ ] Exception during parsing a blueprint with missing symbol

  #### Given

  ```
  # Posts [/posts]
  + Model (application/json)

          {...}

  ## List [GET]

  + Response 200

      [Post][]  
  ```

  #### Actual

  ```json
  error: (1)  parser exception: 'map::at'
  warning: (10)  response is expected to be a pre-formatted code block, every of its line indented by exactly 4 spaces or 1 tabs :0:0

  {
    "_version": "2.0",
    "metadata": [],
    "name": "",
    "description": "",
    "resourceGroups": []
  }

  ```

  #### Expected

  Note this is a parse result not Snow Crash output :(

  ```json
  {
      "warnings": [],
      "error": {
          "code": 3,
          "message": "undefined symbol 'Post'",
          "location": [
              {
                  "index": 95,
                  "length": 8
              }
          ]
      },
      "_version": "1.0"
  }  
  ```

  Expection is thrown
