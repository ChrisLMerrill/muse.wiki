System Variables are value sources (type _sysvar_) that are made available by Muse, or by custom providers added to a project. A value source to access the _task_ system variable looks like this:

    { "type" : "sysvar", "source" : { "type" : "string", "value", "task" }

Many system variables have multiple properties that can be accessed, such as the _task_ system variable. To access those properties, use a _Property_ source, as in this example which accesses the id property of the task:

    { "type" : "property", "sourceMap" : {
            "name" : { "value" : "id", "type" : "string" },
            "target" : { "type" : "sysvar", "source" : { "value" : "task", "type" : "string" } } }

# Custom system variables

To provide a custom system variable in a project, implement the SystemVariableProvider interface. For examples, see the implementors in the same package.

# Muse system variables

## Environment

The environment system variable (_env_) provides access to the local environment. The properties on this variable include:

1. vars - a name/value pair mapping of the environment variables provided by the parent process
2. props - a name/value pair mapping of the Java properties (System.getProperties())
3. username - the username, as passed as a Java system property _user.name_
4. hostname - the hostname, as passed by these environment variables: _COMPUTERNAME_ on Windows, _HOSTNAME_ on Unix/Linux/MacOS

With the _vars_ and _props_ properties of the _env_ variable, individual values can be accessed with a Property Source.

As an example, accessing the _user_ name java property within the _env_ system variable requires a doubly-nested property source wrapping the _env_ system variable:

    { "type" : "property", "sourceMap" : {
        "name" : { "value" : "user.name", "type" : "string" },
        "target" : { "type" : "property", "sourceMap" : {
          "name" : { "value" : "props", "type" : "string" },
          "target" : { "type" : "sysvar", "source" : 
            { "value" : "env", "type" : "string" } } } } } }

## Task

When running within the context of a MuseTask, the _task_ variable is available. The properties available from the task variable are:

1. id - the resource id of the task in the project
2. tags - a list of tags that have been applied to the task

## Variable List Id

When running within a ContextInitializer, the _varlistid_ variable provides the id of the variable list currently under consideration. See the [ContextInitializer](https://github.com/ChrisLMerrill/muse/wiki/More-Project-Assets#context-initializers) docs for an example of usage.