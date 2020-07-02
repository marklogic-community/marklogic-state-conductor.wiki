# State Machine Definition (Top Level Fields)				
## Comment	
yes	no	A human-readable description of the state machine.	
## StartAt	
yes	yes	A string that must exactly match (is case sensitive) the name of one of the state objects.	
## TimeoutSeconds	
no	no	The maximum number of seconds an execution of the state machine can run. If it runs longer than the specified time, the execution fails with a States.Timeout Error Name.	
Version	yes	no	The version of the Amazon States Language used in the state machine (default is "1.0").	State Conductor doesn't do anything with this field
## mlDomain
marklogic	yes	Object which defines the MarkLogic scope(s) for which documents this state machine should process	Non-standard ML Specific field
## States
	yes	yes	An object containing a comma-delimited set of states	
				
# mlDomain				
## context
marklogic	
yes	an array of scope rules to define documents this state machine should apply be applied to	
## context[].scope
	marklogic	yes	the scope of the corresponding value field	one of "collection", "directory", or "query"
## context[].value
	marklogic	yes	the value of the collection, directory, or serialized cts-query to match against documents	query should be a ## ## serialized json cts query
				
# State (Type="Task")				
## Type	
yes	yes	the state's type	Task
## Comment
	yes	no	Holds a human-readable description of the state	
## Next
	yes	yes (or End)	The name of the next state that is run when the current state finishes. Some state types, such as Choice, allow multiple ## transition
 states	one of "Next" or "End" is required
## End
	yes	yes (or Next)	Designates this state as a terminal state (ends the execution) if set to true. There can be any number of terminal states per state machine. Only one of Next or End can be used in a state. Some state types, such as Choice, don't support or use the End field	one of "Next" or "End" is required
## InputPath
	yes	no	A path that selects a portion of the state's input to be passed to the state's task for processing. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing)	
## OutputPath
	yes	no	A path that selects a portion of the state's input to be passed to the state's output. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing	
Resource	yes	yes	A URI, especially an Amazon Resource Name (ARN) that uniquely identifies the specific task to execute	In ML, this should be the path to a module to be invoked
Parameters	yes	no	Used to pass information to the API actions of connected resources. The parameters can use a mix of static JSON and JsonPath. For more information, see Pass Parameters to a Service API	
## ResultPath
	no	no	Specifies where (in the input) to place the results of executing the task that's specified in Resource. The input is then filtered as specified by the OutputPath field (if present) before being used as the state's output. For more information, see path.	
## Retry
	yes	no	An array of objects, called Retriers, that define a retry policy if the state encounters runtime errors. For more information, see Examples Using Retry and Using Catch	
## Catch
	yes	no	An array of objects, called Catchers, that define a fallback state. This state is executed if the state encounters runtime errors and its retry policy is exhausted or isn't defined. For more information, see Fallback States	
## TimeoutSeconds
	no	no	If the task runs longer than the specified seconds, this state fails with a States.Timeout error name. Must be a positive, non-zero integer. If not provided, the default value is 99999999. The count begins after the task has been started, for example, when ActivityStarted or LambdaFunctionStarted are logged in the Execution event history.	
## HeartbeatSeconds
	no	no	If more time than the specified seconds elapses between heartbeats from the task, this state fails with a States.Timeout error name. Must be a positive, non-zero integer less than the number of seconds specified in the TimeoutSeconds field. If not provided, the default value is 99999999. For Activities, the count begins when GetActivityTask receives a token and ActivityStarted is logged in the Execution event history.	
				
# State (Type="Pass")				
## Type	
yes	yes	the state's type	Pass
## Comment
yes	no	Holds a human-readable description of the state	
## Next
	yes	yes (or End)	The name of the next state that is run when the current state finishes. Some state types, such as Choice, allow multiple transition states	one of "Next" or "End" is required
## InputPath
	yes	no	A path that selects a portion of the state's input to be passed to the state's task for processing. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing)	
## OutputPath
	yes	no	A path that selects a portion of the state's input to be passed to the state's output. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing	
## Result
	yes	no	Treated as the output of a virtual task to be passed to the next state, and filtered as specified by the ResultPath field (if present)	
## ResultPath
	no	no	Specifies where (in the input) to place the "output" of the virtual task specified in Result. The input is further filtered as specified by the OutputPath field (if present) before being used as the state's output. For more information, see Input and Output Processing	
Parameters	yes	no	Create a collection of key-value pairs that will be passed as input. Values can be static, or selected from the input with a path. For more information, see InputPath and Parameters.	
				
# State (Type="Succeed")				
## Type	
yes	yes	the state's type	Succeed
## 
Comment	yes	no	Holds a human-readable description of the state	
				
# State (Type="Fail")				
## Type
	yes	yes	the state's type	Fail
## Comment
	yes	no	Holds a human-readable description of the state	
## Cause
	no	no	Provides a custom failure string that can be used for operational or diagnostic purposes.	
## Error
	no	no	Provides an error name that can be used for error handling (Retry/Catch), operational, or diagnostic purposes.	
				
# State (Type="Choice")				
## Type
	yes	yes	the state's type	Task
## Comment
yes	no	Holds a human-readable description of the state	
## Next	
yes	yes (or End)	The name of the next state that is run when the current state finishes. Some state types, such as Choice, allow multiple ## ## ## transition states	one of "Next" or "End" is required
## InputPath
	yes	no	A path that selects a portion of the state's input to be passed to the state's task for processing. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing)	
## OutputPath
	yes	no	A path that selects a portion of the state's input to be passed to the state's output. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing	
## ResultPath
	no	no	Specifies where (in the input) to place the results of executing the task that's specified in Resource. The input is then filtered as specified by the OutputPath field (if present) before being used as the state's output. For more information, see path.	
## Catch
	yes	no	An array of objects, called Catchers, that define a fallback state. This state is executed if the state encounters runtime errors and its retry policy is exhausted or isn't defined. For more information, see Fallback States	
## Choices
	yes	yes	An array of Choice Rules that determines which state the state machine transitions to next	
## Choices[].Resource
	marklogic	yes	Defines the ML module which should be invoke (must turn boolean)	Non-Standard ML specific field
## Choices[].Next
	yes	yes	The state to transition to should this choice match	
## Choices[].****	yes	no		No other choice rule fields are currently supported
				
## Default	yes	no	The name of the state to transition to if none of the transitions in Choices is taken.	
				
# State (Type="Wait")				
## Type	
yes	yes	the state's type	Task
## Comment
	yes	no	Holds a human-readable description of the state	
## Next
	yes	yes (or End)	The name of the next state that is run when the current state finishes. Some state types, such as Choice, allow multiple transition states	one of "Next" or "End" is required
## End
	no	yes (or Next)	Designates this state as a terminal state (ends the execution) if set to true. There can be any number of terminal states per state machine. Only one of Next or End can be used in a state. Some state types, such as Choice, don't support or use the End field	one of "Next" or "End" is required
## InputPath
	no	no	A path that selects a portion of the state's input to be passed to the state's task for processing. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing)	
## OutputPath
	no	no	A path that selects a portion of the state's input to be passed to the state's output. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing	
## Seconds
	yes	yes	A time, in seconds, to wait before beginning the state specified in the Next field.	one of Seconds, Timestamp, SecondsPath, TimestampPath required
## Timestamp
	yes	yes	An absolute time to wait until beginning the state specified in the Next field.	one of Seconds, Timestamp, SecondsPath, TimestampPath required
## SecondsPath
	yes	yes	A time, in seconds, to wait before beginning the state specified in the Next field, specified using a path from the state's input data.	one of Seconds, Timestamp, SecondsPath, TimestampPath required
TimestampPath	yes	yes	An absolute time to wait until beginning the state specified in the Next field, specified using a path from the state's input data.	one of Seconds, Timestamp, SecondsPath, TimestampPath required
				
# State (Type="Parallel") NOT SUPPORTED				
## Type
	no	yes	the state's type	Task
## Comment
	no	no	Holds a human-readable description of the state	
## Next
	no	yes (or End)	The name of the next state that is run when the current state finishes. Some state types, such as Choice, allow multiple transition states	one of "Next" or "End" is required
## End
	no	yes (or Next)	Designates this state as a terminal state (ends the execution) if set to true. There can be any number of terminal states per state machine. Only one of Next or End can be used in a state. Some state types, such as Choice, don't support or use the End field	one of "Next" or "End" is required
## InputPath
	no	no	A path that selects a portion of the state's input to be passed to the state's task for processing. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing)	
## OutputPath
	no	no	A path that selects a portion of the state's input to be passed to the state's output. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing	
## Branches
	no	yes	An array of objects that specify state machines to execute in parallel. Each such state machine object must have fields named States and StartAt, whose meanings are exactly like those in the top level of a state machine.	
## ResultPath
	no	yes	Specifies where (in the input) to place the output of the branches. The input is then filtered as specified by the OutputPath field (if present) before being used as the state's output. For more information, see Input and Output Processing.	
## Retry
	no	no	An array of objects, called Retriers, that define a retry policy if the state encounters runtime errors. For more information, see Examples Using Retry and Using Catch	
## Catch
	no	no	An array of objects, called Catchers, that define a fallback state. This state is executed if the state encounters runtime errors and its retry policy is exhausted or isn't defined. For more information, see Fallback States	
				
# State (Type="Map") NOT SUPPORTED				
## Type
	no	yes	the state's type	Task
## Comment
	no	no	Holds a human-readable description of the state	
## Next
	no	yes (or End)	The name of the next state that is run when the current state finishes. Some state types, such as Choice, allow multiple transition states	one of "Next" or "End" is required
## End
	no	yes (or Next)	Designates this state as a terminal state (ends the execution) if set to true. There can be any number of terminal states per state machine. Only one of Next or End can be used in a state. Some state types, such as Choice, don't support or use the End field	one of "Next" or "End" is required
## InputPath
	no	no	A path that selects a portion of the state's input to be passed to the state's task for processing. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing)	
## OutputPath
	no	no	A path that selects a portion of the state's input to be passed to the state's output. If omitted, it has the value $ which designates the entire input. For more information, see Input and Output Processing	
## Iterator
	no	yes	The “Iterator” field’s value is an object that defines a state machine which will process each element of the array	
## ItemsPath
	no	no	The “ItemsPath” field’s value is a reference path identifying where in the effective input the array field is found. For more information, see ItemsPath.	
## MaxConcurrency
	no	no	The “MaxConcurrency”field’s value is an integer that provides an upper bound on how many invocations of the Iterator may run in parallel. For instance, a "MaxConcurrency" value of 10 will limit your Map state to 10 concurrent iterations running at one time.	
## ResultPath
	no	yes	Specifies where (in the input) to place the output of the branches. The input is then filtered as specified by the OutputPath field (if present) before being used as the state's output. For more information, see Input and Output Processing.	
## Retry
	no	no	An array of objects, called Retriers, that define a retry policy if the state encounters runtime errors. For more information, see Examples Using Retry and Using Catch	
## Catch
	no	no	An array of objects, called Catchers, that define a fallback state. This state is executed if the state encounters runtime errors and its retry policy is exhausted or isn't defined. For more information, see Fallback States	
				
# Error Handling				
## States.ALL
	yes	n/a	A wildcard that matches any known error name	same as "*"
## States.Timeout
	no	n/a	A Task state either ran longer than the TimeoutSeconds value, or failed to send a heartbeat for a period longer than the HeartbeatSeconds value.	
## States.TaskFailed
	no	n/a	States.TaskFailed	
## States.Permissions
	no	n/a	States.Permissions	
## *	marklogic	n/a	A wildcard that matches any known error name	same as "States.ALL"
fn.error()	marklogic	n/a	The QName of a marklogic reported error	
