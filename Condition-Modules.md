Condition modules are a unique feature of the MarkLogic _State Conductor_. Condition modules are referenced by a [Choice](https://github.com/aclavio/marklogic-state-conductor/wiki/State-Machine-Definition-Syntax#choice) states' choice rules "Resource" field. Custom condition modules can be written in server-side javascript and referenced in your State Machine definition files.

Condition modules are responsible for determining if a branch of a Choice state should be taken.

# Writing Custom Condition modules

Custom condition modules must export a function named `checkCondition` with the following signature:

```javascript
'use strict';

function checkCondition(uri, options = {}, context = {}) {
  // TODO return boolean
  return true;
}

exports.checkCondition = checkCondition;
```

- **uri** - (String) the URI of the in-process document
- **options** - (Object) a JSON object containing values from the "Parameters" field of the current Task state
- **context** - (Object) the JSON context object of the current Execution. Used to pass data between state-machine states.
- return - (Boolean) the value returned by the `checkCondition` function must be truthy or falsey, and represents if the associated branch should be taken.
  - If the return value is `true` the state machine will transition to the state named in the "Next".
  - If the return value is `false` the next choice rule of the current state will be evaluated.

# Referencing Custom Condition modules

Custom condition modules should be deployed alongside any application code to your application's Modules database. They are then referenced by URI relative to the root of that Modules database.

example:

```json
{
  "Type": "Choice",
  "Comment": "example choice state",
  "Choices": [
    {
      "Resource": "/my-application/conditions/option1.sjs",
      "Comment": "checks for option1 condition",
      "Parameters": {
        "param1": "hello",
        "param1": "world"
      },
      "Next": "performOption1"
    },
    {
      "Resource": "/my-application/conditions/option2.sjs",
      "Comment": "checks for option2 condition",
      "Parameters": {
        "paramName": "test"
      },
      "Next": "performOption2"
    },
    {
      "Resource": "/my-application/conditions/option3.sjs",
      "Comment": "checks for option3 condition",
      "Next": "performOption3"
    }
  ],
  "Default": "FallbackState"
}
```
