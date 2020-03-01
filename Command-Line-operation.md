The Muse command-line interface provides a variety of functions, including the ability to run tasks and task suites.

Simply running _muse_ will provide a list of commands:

```
prompt> muse
usage: muse <command> [<args>]

The most commonly used muse commands are:
convert    Convert a SeleniumIDE file into a Muse project resource
create     Create a project resource (task, suite, page, ...)
describe   Describe a type of step or source
help       Display help information
list       List available types (steps, sources)
run        Run a project resource (task, task suite, ...)

See 'muse help <command>' for more information on a specific command.
```

Please note the list and describe commands - as these provide quick access to documentation for the most important components of Muse tasks: _steps_ and _value sources_. Documentation for custom steps (developed by you or other developers on your team) will also appear here, if the conventions are followed.

Start by listing the steps or sources:

```
prompt> muse list steps
Clear (clear-element): Clear an element
Click (click-element): Click an element
```

Then use the describe command with the type_id (in parentheses) to get more detail:

```
prompt> muse describe log-message
Log a message - Write a message to the task event log
type id: log-message

The 'message' source will be resolved and converted to a string. The result is added to a MessageEvent and sent to the event log for the task. It is also sent to the logging output (by default, standard out) at INFO level.
```

Tasks and Task Suites can be run from the command-line:

```
prompt> muse run ex1-GetAndSetVariable-Verify-Equals.json
SUCCESS: Task 'ex1-GetAndSetVariable-Verify-Equals' completed successfully.
```

```
prompt> muse run suite-all.json
1 tasks could not be executed due to errors and 7 tasks completed successfully.
```
