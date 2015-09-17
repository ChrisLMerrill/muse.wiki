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



3. Macros & Functions
4. Web Pages
5. Browser Configuration
6. WebDriver Provider