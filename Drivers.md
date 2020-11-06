The _MarkLogic State Conductor_ requires a **Driver** to process documents and their corresponding state machines. A driver automatically performs the tasks of fetching a listing of State Conductor Executions to be processed, and invoking the processing of these state machines.

A driver will typically run indefinitely until manually terminated. This allows Executions to be processed quickly, as they are created by the State Conductor's triggers, or programitically.

# Included Drivers

- [Data Services](#data-services)
- [CoRB](#corb)

## Data Services <a name="data-services"></a>

> This is the recommended method of runing the `MarkLogic State Conductor` :rocket:

Provides a Java based proxy service that can be used as a stand-alone driver, or integrated into an existing Java application. See the [data services](https://github.com/aclavio/marklogic-state-conductor/tree/master/state-conductor-dataservices) sub-project for details.

## CoRB <a name="corb"></a>

Utilizes MarkLogic's [CoRB2](https://github.com/marklogic-community/corb2) utility to provide driver functionality. See the [corb example](https://github.com/aclavio/marklogic-state-conductor/tree/master/state-conductor-corb-example) project for usage details.
