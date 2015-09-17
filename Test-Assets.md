Test Assets are the things we create to run tests. They are files in the project folder. In the Muse codebase, they are also called project resources.

# Test

A test is the most common asset in Muse projects. 

The JSON file for a test contains:

1. The type 'steppedtest'
2. A [[Step|Step-Reference]] (typically a compound step containing all the test goodness)
3. Default test parameters - default value sources that are needed by the test (e.g. how to connect to a browser)

Here is an example. The beginning declares the resource type:

    { "type" : "steppedtest",

Next, a test variable is set by assigning a named value source in the defaultVariables node:

    "defaultVariables" : {
        "max_loops" : {
            "value" : 2,
            "type" : "integer" } },

Finally, assign a step and it's children

    "step" : {
      "type" : "compound",
      "children" : [ 
          { "type" : "store-variable",
            "sources" : { "name" : { "value" : "counter", "type" : "string" },
    ...


There are several examples in the /examples folder of the distribution.

# Test Suite

A test suite makes it easy to run a group of tests sequentially with a single command. The simplest form of test suite simply contains the ids of the tests to run. This example comes from the muse /examples folder:

    { "type": "suite_of_ids",
      "testIds": [
	"Test1",
	"Test2",
	"TestCallsMacroStep",
	"TestUsesCustomJavaStep",
	"TestUsesCustomJavaStepFromJar",
	"FailingTest",
	"Non-existent test" ] }

There is another type of suite - a parameterized suite. It takes the id of a single test and an array of parameter sets to pass to the test.  The suite will run the test repeatedly with each of the parameter sets passed to it. This example runs test `demo6` with three different browsers:

    { "type":"parameterized_test_suite",
      "testId": "demo6",
      "parameters": [
        {"browser":"chrome", "provider":"local-provider"},
        {"browser":"firefox", "provider":"local-provider"},
        {"browser":"ie", "provider":"local-provider"}
      ] }







3. Macros & Functions
4. Web Pages
5. Browser Configuration
6. WebDriver Provider