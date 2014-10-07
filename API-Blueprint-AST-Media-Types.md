_version: 2.1
metadata:
- name: "FORMAT"
  value: "1A"
- name: "HOST"
  value: "https://dev-api.ae.com"
name: "OAP"
description: "Omnichannel API Proxy is a *centralized abstraction-layer* service for AEO.\n\nThis API documentation is written in the\n[API Blueprint format](http://apiblueprint.org/).\n\nThe source for this documentation is located at\nhttp://stash.ae.com/projects/LABS/repos/oap-docs-2.0\n\nThe pretty version is hosted temporarily at Apiary\nhttp://docs.oapaeo.apiary.io/\n\nThis hosted documentation is available by invitation only.\nand is managed by [Ajay Kanukuntla](mailto:KanukuntlA@ae.com).\n\nWARNING: Editing the hosted version of this documentation\nwill result in your changes being clobbered on the next build from the source.\n\n\n"
resourceGroups:
- name:
  description:
  resources:
  - name: "Cart"
    description: "Some description here\n\n"
    uriTemplate: "/cart"
    model:
      name: "Cart"
      description:
      headers:
      - name: "Content-Type"
        value: "application/json"
      body: "[\n    \"element1\",\n    \"element2\",\n    \"element3\"\n]\n"
      schema: "{\n    \"type\":\"object\",\n    \"$schema\": \"http://json-schema.org/draft-03/schema\",\n    \"id\": \"http://jsonschema.net\",\n    \"required\":false,\n    \"properties\":{\n        \"0\": {\n            \"type\":\"string\",\n            \"id\": \"http://jsonschema.net/0\",\n            \"required\":false\n        },\n        \"1\": {\n            \"type\":\"string\",\n            \"id\": \"http://jsonschema.net/1\",\n            \"required\":false\n        },\n        \"2\": {\n            \"type\":\"string\",\n            \"id\": \"http://jsonschema.net/2\",\n            \"required\":false\n        }\n    }\n}        \n"
    parameters:
    actions:
