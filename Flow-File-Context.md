State Conductor flows use a "context" to define the set of documents they will be automatically applied to.  Document's with the `state-conductor-item` collection that are inserted or modified will be evaluated against each installed Flow file's context(s); for each flow who's context matches a State Conductor Job document will be created.  The Job document will cause the triggering document to be processed by the matching Flow.

Supported Context Scopes:
1. [Collection](#collection)
2. [Directory](#directory)
3. [Query Based](#query)

# Collection Scope <a name="collection"></a>

_TODO_

# Directory Scope <a name="directory"></a>

_TODO_

# Query Scope <a name="query"></a>

_TODO_