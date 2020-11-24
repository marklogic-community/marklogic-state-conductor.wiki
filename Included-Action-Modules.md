The MarkLogic State Conductor includes several out-of-the-box action modules. These action modules can be invoked as a **Resource** in _Task_ states.

- [Add a collection to a document](#add-document-collection)
- [Split a text document](#split-text-document)
- [Run a DHF5 Flow](#run-dhf5-flow)
- [Run a DHF5 Flow's Step ](#run-dhf5-flow-step)
- [Call DHF5 Make Envelope](#run-dhf5-make-envelope)

---

# Common Actions

## Add a collection to a document <a name="add-document-collection"><a>

`/state-conductor/actions/common/examples/add-collections.sjs`

Adds the provided collection(s) to the in-process document.

Parameters:

- **collections** - (Array) the collection(s) to add

```json
{
  "Type": "Task",
  "Comment": "adds a collection to the document",
  "Resource": "/state-conductor/actions/common/examples/add-collections.sjs",
  "Parameters": {
    "collections": ["my-collection"]
  }
}
```

## Split a text document <a name="split-text-document"><a>

`/state-conductor/actions/common/text-file-splitter.sjs`

Splits a delimited text document into individual files. The split files are persisted using the supplied configurations. The content of the in-process document must be a text node, otherwise an exception will be raised.

Parameters:

- **delimiterPattern** - (String) The pattern used for splitting the source document's content. Defaults to "\n".
- **skipHeader** - (Boolean) If the first line of content should be skipped. Defaults to _true_.
- **skipTrailingEOF** - (Boolean) If the final empty line of content should be skipped. Defaults to _false_.
- **targetPrefix** - (String) Directory prefix to use when saving the split documents. Defaults to the in-process document's uri.
- **targetExtension** - (String) File extension to use when saving the split documents. Defaults to ".txt".
- **targetCollections** - (Array) List of collections to apply to the split documents.

```json
{
  "Type": "Task",
  "Comment": "splits a text document into individual files",
  "Resource": "/state-conductor/actions/common/text-file-splitter.sjs",
  "Parameters": {
    "delimiterPattern": "\n",
    "skipHeader": true,
    "skipTrailingEOF": true,
    "targetPrefix": "/splits",
    "targetExtension": ".txt",
    "targetCollections": ["my-collection"]
  }
}
```

---

# Data Hub Framework Actions

## Invoke a DHF Flow (Full) <a name="run-dhf5-flow"><a>

`/state-conductor/actions/common/dhf/dhf5RunFlowAction.sjs`

Runs the named Data Hub Framework 5 flow on the in-process document. Each step of the named flow is executed in sequence; within its own transaction. The result of each step is saved to the _Context_ of the State Conductor Execution document.

Parameters:

- **flowName** - (String) The DHF flow name.
- **flowOptions** - (Object) JSON options to pass to the DHF flow.

```json
{
  "Type": "Task",
  "Comment": "runs the dhf 5 flow named 'testFlow'",
  "Resource": "/state-conductor/actions/common/dhf/dhf5RunFlowAction.sjs",
  "Parameters": {
    "flowName": "testFlow",
    "flowOptions": {
      "param": "Hello World"
    }
  }
}
```

## Invoke a DHF Flow Step <a name="run-dhf5-flow-step"><a>

`/state-conductor/actions/common/dhf/dhf5RunFlowStepAction.sjs`

Runs the given step of a Data Hub Framework 5 flow on the in-process document. The result of the step is saved to the _Context_ of the State Conductor Execution document.

Parameters:

- **flowName** - (String) The DHF flow name.
- **step** - (Number) The step number to be executed.
- **flowOptions** - (Object) JSON options to pass to the DHF flow.

```json
{
  "Type": "Task",
  "Comment": "runs the dhf 5 flow named 'testFlow', step #1",
  "Resource": "/state-conductor/actions/common/dhf/dhf5RunFlowStepAction.sjs",
  "Parameters": {
    "flowName": "testFlow",
    "step": 1,
    "flowOptions": {
      "param": "Hello World"
    }
  }
}
```

## Create a document envelope <a name="run-dhf5-make-envelope"><a>

`/state-conductor/actions/common/dhf/dhf5MakeEnvelopeStep.sjs`

Executes the Data Hub Framework 5 "Make Envelope" function on the in-process document.

Parameters:

- **collections** - (Array) List of collection to be applied to the in-process document.

```json
{
  "Type": "Task",
  "Comment": "runs the dhf 5 flow named 'testFlow', step #1",
  "Resource": "/state-conductor/actions/common/dhf/dhf5MakeEnvelopeStep.sjs",
  "Parameters": {
    "collections": ["my-collection"]
  }
}
```
