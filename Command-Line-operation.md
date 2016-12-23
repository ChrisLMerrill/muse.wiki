The Muse command-line interface provides a variety of functions, including the ability to start the visual editors (GUI).

Simply running //muse// will provide a list of commands:

[[code]]
prompt> muse
usage: muse <command> [<args>]

The most commonly used muse commands are:
    convert    Convert a SeleniumIDE file into a Muse project resource
    create     Create a project resource (test, suite, page, ...)
    ...

See 'muse help <command>' for more information on a specific command.
[[/code]]

Please note the list and describe commands - as these provide quick access to documentation for the most important components of Muse tests: //steps// and //value sources//. Documentation for custom steps (developed by you or other developers on your team) will also appear here, if the conventions are followed.

Start by listing the steps or sources:

[[code]]
prompt> muse list steps
Clear (clear-element): Clear an element
Click (click-element): Click an element
[[/code]]

Then use the describe command with the type_id (in parentheses) to get more detail:

[[code]]
prompt> muse describe log-message
Log a message - Write a message to the test event log
type id: log-message

The 'message' source will be resolved and converted to a string. The result is added to a MessageEvent and sent to the event log for the test. It is also sent to the logging output (by default, standard out) at INFO level.
[[/code]]

Tests and Test Suites can be run from the command-line:

`prompt> muse run ex1-GetAndSetVariable-Verify-Equals.json`
`SUCCESS: Test 'ex1-GetAndSetVariable-Verify-Equals' completed successfully.`

`prompt> muse run suite-all.json`
`1 tests could not be executed due to errors and 7 tests completed successfully.`


+ Starting a Visual Editor

To start the visual editor for a project resource, use the edit command:

[[code]]
muse edit ex1-GetAndSetVariable-Verify-Equals.json
[[/code]]