MarkLogic State Conductor Glossary of Terms

# Target Document <a name="target"></a>

The MarkLogic content document which is being processed by one or more state-machines.

# Flow File <a name="flow"></a>

The State Machine definition. Written in [ASL](#asl) syntax. Stored in the application's content database.

# Job Document <a name="job"></a>

The tracking document which the State Conductor uses to move a document through a state-machine. Stores context and provenance information relevant to the state-machine. These documents are stored by default in the "state-conductor-jobs" database. Each [Target Document](#target) will have a corresponding Job Document for each state-machine it has been processed by.

# Driver <a name="driver"></a>

The process which fetches and executes the state-machine processing of [Job Documents](#job). This process can be internal or external to MarkLogic. A driver will typically run continuously, processing new jobs as they are created.

# State <a name="state"></a>

An individual processing step within a state-machine as defined by the [Flow File](#flow).

# Amazon States Language (ASL) <a name="asl"></a>

_TODO_

# Context <a name="context"></a>

_TODO_

# Action Module <a name="action"></a>

_TODO_

# Condition Module <a name="condition"></a>

_TODO_
