The _MarkLogic State Conductor_ requires a **Driver** to process documents and their corresponding state machines. A driver automatically performs the tasks of fetching a listing of Jobs to be processed, and invoking the processing of these Jobs.

A driver will typically run indefinitely until manually terminated. This allows Jobs to be processed quickly, as they are created by the State Conductor's triggers, or programitically.

# Included Drivers

- [CPF](#cpf)
- [CoRB](#corb)
- [Data Services](#data-services)

## CPF <a name="cpf"></a>
_DEPRECATED_

Utilizes MarkLogic's [Content Processing Framework](https://docs.marklogic.com/guide/cpf). Provides the benifit of encapsulating the State Conductor framework entirely within MarkLogic - no outside processes required.

Installed as a seperate mlBundle. Add the following to your gradle dependencies:

```
mlBundle "com.marklogic:marklogic-state-conductor-cpf:0.4.1"
```

Add the following to your gradle project's properties file to ensure that the CPF configurations are installed in the required location:
```
mlCpfDatabaseName=state-conductor-triggers
```

## CoRB <a name="corb"></a>

Utilizes MarkLogic's [CoRB2](https://github.com/marklogic-community/corb2) utility to provide driver functionality. See the [corb example](https://github.com/aclavio/marklogic-state-conductor/tree/master/state-conductor-corb-example) project for usage details.

## Data Services <a name="data-services"></a>

Provides a Java based proxy service that can be used as a stand-alone driver, or integrated into an existing Java application. See the [data services](https://github.com/aclavio/marklogic-state-conductor/tree/master/state-conductor-dataservices) sub-project for details.
