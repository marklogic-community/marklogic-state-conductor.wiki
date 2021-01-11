# MarkLogic State Conductor - Quick Start Guide

The _State Conductor_ requires [ml-gradle](https://github.com/marklogic-community/ml-gradle) as its build and deployment tool. If you're adding the _State Conductor_ to an existing ml-gradle project, begin by adding the required [dependencies](#dependencies). Otherwise, you must first create a new ml-gradle project by following this [guide](https://github.com/marklogic-community/ml-gradle#start-using-ml-gradle).

## Add the State Conductor dependencies <a name="dependencies"></a>

The _State Conductor_ is distributed as an [mlBundle](https://github.com/marklogic-community/ml-gradle/wiki/Bundles) for `ml-gradle` projects. Within you project's `build.gradle` file, make the following changes:

Add the following as a `repository`

```
maven {
  url {"https://dl.bintray.com/aclavio/maven"}
}
```

Add the mlBundle as a `dependency`

```
mlBundle "com.marklogic:marklogic-state-conductor:0.8.0"
```

## Create State Machine definitions

Next you must define one or more state machine's to process your data. By default, state machines are loaded into you project's content database under a folder named `state-conductor-state-machine`. Within your project's `src/main` directory, create a `ml-data` directory if one does not already exist. Then within that folder, create a `state-conductor-state-machine` sub-directory; This is where you should place any state machines you create. Utilizing this folder will also ensure state machine definitions will be deployed with the correct collections and permissions.

Create one or more state machines using the supported [syntax](https://github.com/aclavio/marklogic-state-conductor/wiki/State-Machine-Definition-Syntax). Your state machine definitions should be saved using a `.asl.json` extension. Your state machines's states can be composed using the [built-in action modules](https://github.com/aclavio/marklogic-state-conductor/wiki/Included-Action-Modules), and/or custom action and condition modules. See the `state-conductor-examples` project for [examples](https://github.com/aclavio/marklogic-state-conductor/tree/develop/state-conductor-example/src/main/ml-data/state-conductor-flow).

## Create Action Modules

States with a type of "Task" utilize action modules to process data. [Action modules](https://github.com/aclavio/marklogic-state-conductor/wiki/Action-Modules) are server-side-javascript which implement a specific function signature. Custom action modules should be saved along with other code under a sub-directory of the project's `ml-modules` directory. By convention it is recommended to use the following folder structure: `ml-modules/root/ext/state-conductor/${state-machine-name}/actions`.

The _State Conductor_ mlBundle ships with several [included action modules](https://github.com/aclavio/marklogic-state-conductor/wiki/Included-Action-Modules).

## Create Condition Modules

States with a type of "Choice" utilize one or more condition modules to analyze data. [Custom condition modules](https://github.com/aclavio/marklogic-state-conductor/wiki/Condition-Modules) are server-side-javascript which implement a specific function signature. Custom condition modules should be saved along with other code under a sub-directory of the project's `ml-modules` directory. By convention it is recommended to use the following folder structure: `ml-modules/root/ext/state-conductor/${state-machine-name}/conditions`.

## Deploy

The _State Conductor_ is deployed using standard ml-gradle commands. Custom code is deployed alongside project code, and state machine definitions are deployed with project data.

To deploy everything:

```
./gradlew mlDeploy
```

To just deploy custom modules:

```
./gradlew mlLoadModules
```

To just deploy state machine definitions:

```
./gradlew mlLoadData
```

## Start the Driver

The _State Conductor_ uses a "driver" application to coordinate the flow of data through the installed state machines. We recommend utilizing the [Data Services Driver](https://github.com/aclavio/marklogic-state-conductor/tree/master/state-conductor-dataservices) for ease of use.

[Download](https://github.com/aclavio/marklogic-state-conductor/releases) the driver's jar file from the release page, and save it to a local directory. Create a configuration file in that directory named `application.properties` with the following properties:

```
mlHost=localhost
mlPort=8888
username=admin
password=######
```

Adjust for your environment as needed. The hostname and port should be that of your MarkLogic application's primary app-server.

Start the driver:

```
java -jar state-conductor-dataservices-0.8.0.jar --config application.properties
```

## Add Data

The final step is to add data to test your state machines. The data can be inserted into MarkLogic via any means (QConsole, Rest, Client API, etc). Be sure the data matches the "context" of one or more of the installed state machines. Now your up and running with the State Conductor!

## Next Steps

Review the [State Conductor Wiki](https://github.com/aclavio/marklogic-state-conductor/wiki)
