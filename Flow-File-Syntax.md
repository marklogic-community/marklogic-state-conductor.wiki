# MarkLogic State Conductor - Flow File Syntax

State Conductor flows are defined using a subset of [Amazon States Language (ASL)](https://states-language.net/spec.html).  The syntax below is directly derived from the ASL specification, with any customizations or omissions noted.

1. [State Machine Definition](#top-level-fields)
2. [mlDomain](#mldomain)
3. State Types
    1. [Task](#task)
    2. [Choice](#choice)
    3. [Pass](#pass)
    4. [Succeed](#succeed)
    5. [Fail](#fail)

> **Required** fields are indicated in **bold**.  
> ~~Unsupported~~ fields are indicated with ~~strikethrough~~.  
> Field names are case-sensitive. 

## State Machine Definition (Top Level Fields) <a name="top-level-fields"></a>

* **Comment** - A human-readable description of the state machine.
* **StartAt** - A string that must exactly match (is case sensitive) the name of one of the state objects.
* **mlDomain** - Object which defines the MarkLogic scope(s) for which documents this state machine should process. _State Conductor Custom_
* **States** - An object containing a comma-delimited set of states.
* ~~TimeoutSeconds~~ - The maximum number of seconds an execution of the state machine can run. If it runs longer than the specified time, the execution fails with a States.Timeout Error Name.

```json
{
  "Comment": "example flow",
  "mlDomain": {
    "context": [
      {
        "scope": "collection",
        "value": "example"
      }
    ]
  },
  "StartAt": "state1",
  "States": {
      
  }
}
```

## mlDomain <a name="mldomain"></a>

A _State Conductor_ custom block used to define the set of documents to which this state machine will apply.  If more than one context is defined they are "OR'd" together (ie: a document matching any of the contexts will be considered in-scope for this state machine).  If no contexts are defined, then no document's will have this state machine automatically applied; however documents can be manually added via API calls.

* **context** - an array of scoping rules to define documents this state machine should be applied to.
  * **scope** - the scope of the corresponding value field.  One of "collection", "directory", or "query".
  * **value** - the value of the collection, directory, or serialized cts-query to match documents against.

```json
{
    "context": [
        {
            "scope": "collection",
            "value": "example"
        },
        {
            "scope": "directory",
            "value": "/example/"
        },
        {
            "scope": "query",
            "value": "{\"andQuery\":{\"queries\":[{\"collectionQuery\":{\"uris\":[\"example\"]}}, {\"elementValueQuery\":{\"element\":[\"name\"], \"text\":[\"Jane Doe\"], \"options\":[\"lang=en\"]}}]}}"
        }
    ]
}
```

## State (Type="Task") <a name="task"></a>

_TODO_

```json
{
  "Type": "Task",
  "End": true,
  "Comment": "runs an example DHF step",
  "Resource": "/state-conductor/actions/common/dhf/dhf5RunFlowStepAction.sjs",
  "Parameters": {
    "flowName": "exampleDhfFlow",
    "step": 1,
    "flowOptions": {
        "opt1": "value"
    }
  },
  "Catch": [
    {
      "ErrorEquals": ["States.ALL"],
      "Next": "FailState"
    }
  ]
}
```

## State (Type="Choice") <a name="choice"></a>

_TODO_

```json
{
  "Type": "Choice",
  "Comment": "example choice state",
  "Choices": [
    {
      "Resource": "/ext/state-conductor/example-flow/option1.sjs",
      "Comment": "checks for option1 condition",
      "Parameters": {
        "param1": "hello",
        "param1": "world"
      },
      "Next": "performOption1"
    },
    {
      "Resource": "/ext/state-conductor/example-flow/option1.sjs",
      "Comment": "checks for option2 condition",
      "Parameters": {
        "paramName": "test"
      },
      "Next": "performOption2"
    }
  ],
  "Default": "FallbackState",
  "Catch": [
    {
      "ErrorEquals": ["States.ALL"],
      "Next": "FailState"
    }
  ]
}
```

## State (Type="Pass") <a name="pass"></a>

_TODO_

```json
```

## State (Type="Succeed") <a name="succeed"></a>

_TODO_

```json
```

## State (Type="Fail") <a name="fail"></a>

_TODO_

```json
```