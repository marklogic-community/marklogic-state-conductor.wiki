The MarkLogic State Conductor includes several out-of-the-box action modules.  These action modules can be invoked as a *Resource* in _Task_ states.

***
# Common Actions

## Add a collection to a document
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

## Split a text document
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


***
# Data Hub Framework Actions

## Invoke a DHF Flow (Full)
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

## Invoke a DHF Flow Step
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

## Create a document envelop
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