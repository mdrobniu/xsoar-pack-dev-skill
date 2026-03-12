# XSOAR YAML Templates Reference

## Integration YAML Template

```yaml
commonfields:
  id: <Integration ID - unique>
  version: -1
name: <Integration Name>
display: <Display Name shown in UI>
category: <Category>
description: <Short description>
configuration:
- display: Server URL
  name: url
  type: 0
  required: true
  section: Connect
- display: API Key
  name: apikey
  type: 4
  required: true
  section: Connect
  hidden:
  - xsoar
- displaypassword: API Key
  name: apikey
  type: 9
  required: true
  section: Connect
  hiddenusername: true
- display: Trust any certificate (not secure)
  name: insecure
  type: 8
  required: false
  section: Connect
  advanced: true
- display: Use system proxy settings
  name: proxy
  type: 8
  required: false
  section: Connect
  advanced: true
- display: Fetch incidents
  name: isFetch
  type: 8
  required: false
  section: Collect
- display: Incident type
  name: incidentType
  type: 13
  required: false
  section: Connect
- display: Maximum number of incidents per fetch
  name: max_fetch
  defaultvalue: '50'
  type: 0
  required: false
  section: Collect
- display: First fetch time
  name: first_fetch
  defaultvalue: '3 days'
  type: 0
  required: false
  section: Collect
  additionalinfo: 'e.g., 3 days, 1 week'
script:
  type: python
  subtype: python3
  dockerimage: demisto/python3:3.10.14.100715
  isfetch: false
  commands:
  - name: prefix-command-name
    description: Short description of the command.
    arguments:
    - name: arg_name
      required: true
      description: Description of the argument.
      default: false
      isArray: false
    - name: list_arg
      required: false
      description: Comma-separated list of values.
      isArray: true
    - name: optional_arg
      required: false
      description: Optional argument.
      defaultValue: 'default'
      auto: PREDEFINED
      predefined:
      - option1
      - option2
    outputs:
    - contextPath: Prefix.Object.Field
      description: Description of the output field.
      type: String
    - contextPath: Prefix.Object.ID
      description: The object ID.
      type: Number
  runonce: false
fromversion: 6.0.0
tests:
- No tests (comment with parenthetical explanation)
```

## Script YAML Template

```yaml
commonfields:
  id: <ScriptID>
  version: -1
name: <ScriptName>
comment: <Description of what the script does>
type: python
subtype: python3
dockerimage: demisto/python3:3.10.14.100715
tags:
- utility
enabled: true
args:
- name: arg_name
  required: true
  description: Description.
  default: false
outputs:
- contextPath: Script.Output.Field
  description: Description.
  type: String
scripttarget: 0
runonce: false
fromversion: 6.0.0
tests:
- No tests
```

## Playbook YAML Template

```yaml
id: <PlaybookID>
version: -1
name: <Playbook Display Name>
description: <Description>
starttaskid: '0'
tasks:
  '0':
    id: '0'
    taskid: <uuid>
    type: start
    task:
      id: <uuid>
      version: -1
      name: ''
      iscommand: false
      brand: ''
    nexttasks:
      '#none#':
      - '1'
    separatecontext: false
    view: |-
      {"position":{"x":450,"y":50}}
    note: false
    timertriggers: []
    ignoreworker: false
    skipunavailable: false
    quietmode: 0
  '1':
    id: '1'
    taskid: <uuid>
    type: regular
    task:
      id: <uuid>
      version: -1
      name: Run Command
      description: ''
      script: '|||prefix-command-name'
      type: regular
      iscommand: true
      brand: <IntegrationName>
    scriptarguments:
      arg_name:
        simple: ${inputs.arg_value}
    nexttasks:
      '#none#':
      - '2'
    separatecontext: false
    view: |-
      {"position":{"x":450,"y":200}}
  '2':
    id: '2'
    taskid: <uuid>
    type: title
    task:
      id: <uuid>
      version: -1
      name: Done
      type: title
      iscommand: false
      brand: ''
    separatecontext: false
    view: |-
      {"position":{"x":450,"y":400}}
view: |-
  {"linkLabelsPosition":{},"paper":{"dimensions":{"height":500,"width":375,"x":50,"y":50}}}
inputs:
- key: arg_value
  value: {}
  required: false
  description: Input description.
  playbookInputQuery:
outputs: []
fromversion: 6.0.0
tests:
- No tests
```

## Argument Type Reference

| Type | Value | Example |
|------|-------|---------|
| Short Text | 0 | Server URL, IDs |
| Encrypted | 4 | API Keys, Tokens |
| Boolean | 8 | True/False toggles |
| Authentication | 9 | Username + Password |
| JSON | 12 | Complex objects |
| Incident Type | 13 | Incident type selector |
| Single Select | 15 | Dropdown with options |
| Multi Select | 16 | Multi-option selector |
| Long Text | 17 | Large text areas |

## Configuration Section Values

| Section | Purpose |
|---------|---------|
| Connect | Connection settings (URL, credentials, proxy, SSL) |
| Collect | Data collection settings (fetch, polling, filters) |
