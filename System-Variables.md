System Variables are value sources (type _sysvar_) that are made available by Muse, or by custom providers added to a project. A value source to access the _test_ system variable looks like this:

    { "type" : "sysvar", "source" : { "type" : "string", "value", "test" }

Many system variables have multiple properties that can be accessed, such as the _test_ system variable. To access those properties, use a _Property_ source, as in this example which accesses the id property of the test:

    { "type" : "property", "sourceMap" : {
            "name" : { "value" : "id", "type" : "string" },
            "target" : { "type" : "sysvar", "source" : { "value" : "test", "type" : "string" } } }

# Custom system variables

To provide a custom system variable in a project, implement the SystemVariableProvider interface. See the implementors in the same package as examples.

# Muse system variables

## Environment

The Environment system variable (_env_) provides access to the local environment. The properties on this variable include:

1. vars - a name/value pair mapping of the environment variables provided by the parent process
2. props - a name/value pair mapping of the Java properties (System.getProperties())
3. username - the username (as passed as a Java system property _user.name_
4. hostname - the username (as passed as an environment variable: _COMPUTERNAME_ on Windows, _HOSTNAME_ on linux
