# What are Project Resources?

Project Resources are the things we create to build and support automation. They are files in the project folder. 

# Task

A task is the most common resource in Muse projects. 

The JSON file for a task contains:

1. The type 'steppedtask'
2. A [[Step|Step-Reference]] (typically a compound step containing all the taskgoodness)
3. Default task parameters - default value sources that are needed by the task (e.g. how to connect to a browser)

Here is an example. The beginning declares the resource type:

    { "type" : "steppedtask",

Next, a task variable is set by assigning a named value source in the defaultVariables node:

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


There are several examples in the [Muse Examples](https://github.com/ChrisLMerrill/muse-examples) project.

Most of complexity of a task is in the steps it contains, so see the [[Step Reference|Step-Reference]] and [[Value Source Reference|Value-Source-Reference]] for more on configuring tasks.

# Task Suite

A task suite makes it easy to run a group of tasks sequentially with a single command. The simplest form of task suite simply contains the ids of the tasks to run. This example comes from the [Muse Examples](https://github.com/ChrisLMerrill/muse-examples) project:

    { "type": "suite_of_ids",
      "taskIds": [
	"Task1",
	"Task2",
	"TaskCallsMacroStep",
	"TaskUsesCustomJavaStep",
	"TaskUsesCustomJavaStepFromJar",
	"FailingTask",
	"Non-existent task" ] }

## Parameterized task suite

This type of suite takes the id of a single task and an array of parameter sets to pass to the task.  The suite will run the task repeatedly with each of the parameter sets passed to it. This example runs task `demo6` with three different browsers:

    { "type":"parameterized_task_suite",
      "taskId": "demo6",
      "parameters": [
        {"browser":"chrome", "provider":"local-provider"},
        {"browser":"firefox", "provider":"local-provider"},
        {"browser":"ie", "provider":"local-provider"}
      ] }

# Macro & Function

Macros and functions are custom steps developed for the project to allow re-use of the same task logic in multiple tasks. They are declared much like a task: they have a type-id (`macro` or `function`) and a [[Step|Step-Reference]] but no `defaultVariables` parameter.  See the [Muse Examples](https://github.com/ChrisLMerrill/muse-examples) project. 

# Web Page

A Web Page contains a map of elements (by name) with a corresponding value source that locates the element on the page. By using a page-element source (referencing this page/element pair) to locate the element, the element can be used in multiple tasks without duplicating the element source. Later, when that element source needs to be changed, it can be changed in one place to affect all tasks.

This example shows a page with three elements:

    { "type" : "page",
      "elements" : {
        "username" : {
          "locator" : { "type" : "element-name", "source" : { "value" : "log", "type" : "string" } } ,}
        "password" : {
          "locator" : { "type" : "element-name", "source" : { "value" : "pwd", "type" : "string" } } },
        "submit" : {
          "locator" : { "type" : "element-id", "source" : { "value" : "wp-submit", "type" : "string" } } } } }

# Variable List

A list of name/value pairs that can be used to inject parameters into a task, via variables in the execution context.

In this example, the list provides two parameters for a task: username and password. The username and password can then be accessed as a context variable by any step or value source. This allows the username and password to exist in a single place. When it changes, there is only one place to update for all tasks.

    { "type" : "variables",
        "variables" : {
            "username" : { "type" : "string", value : "bob" },
            "password" : { "type" : "string", value : "abc123" } } } 

# Context Initializers

A context initializer sets variables in the execution context prior to beginning a task.

Configuration of a context initializer currently supports injecting values from a Variable List (called a Variable List Initializer). Each of these can also have a value source attached: this source must evaluate to _true_ for the list variables to be applied to the context. In this example, the _project-vars_ variable list is always applied to a task:

    { "type" : "context-initializers",
      "variableListInitializers" : [
  	  { "variableListId" : "project-vars",
  	    "includeCondition" : { "value" : true, "type" : "boolean" } } ] }

# Browser Capabilities

This resource is used to create the DesiredCapabilites object that is passed to WebDriver when starting a browser. This example chooses any available Chrome browser:

    { "type":"selenium-capabilities",
      "capabilities": {
        "browserName":"chrome",
        "platform":"ANY",
        "version":"ANY" } }

# WebDriver Provider

Used in conjunction with the Browser Capabilities, the WebDriver Provider tells Muse where to look for a WebDriver server. The two typical configurations are local and remote.

This example configures local providers for the four common desktop browsers, along with paths to find the driver server executable needed for starting up the server (if needed).

    { "type" : "webdriver-provider-list",
      "providers" : [
          { "type" : "firefoxdriver-provider"},
          { "type" : "safaridriver-provider"},
          { "type" : "chromedriver-provider", "pathToExe" : "C:\\PathToMy\\webdrivers\\chromedriver\\2.18\\chromedriver.exe"},
          { "type" : "iexploredriver-provider", "pathToExe" : "C:\\PathToMy\\webdrivers\\iedriver\\2.47\\IEDriverServer64.exe" } ] }

This example configures a remote WebDriver connection to a WebDriver grid:

    { "type" : "webdriver-provider-list",
      "providers" : [
            { "type" : "remote-provider", "url" : "http://mygrid.com:4444/" } ] }

