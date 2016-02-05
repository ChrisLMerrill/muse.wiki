# What is a step?

A _Step_ is the basic unit of function in a test. A test executes one or more steps. 

If any steps in a test fail, the test fails.

# What Steps Are Available?

The Muse command-line has a help system to list and describe the available steps. Start by listing the steps:

    > muse list steps
    Click (click-element) Click an element
    Close Browser (close-browser) Close a browser and all associated windows
    Function (callfunction) Call a function
    ...

For each step, the type id is in ()s. You can use the type id with the describe command to get more information about that source:

    > muse describe if
    If - If (condition) is true...
    type id: if
    UI group: Conditionals & Looping
    
    The 'condition' source is resolved evaluated as a boolean. If true, the child steps will be executed.

You can also get the full description of all available steps, by adding the -v (verbose) parameter to the list command: 

    > muse list steps -v
    ---------------------------------------------------------------------------------------------
    Click - Click an element
    type id: click-element
    UI group: Selenium
    
    Resolves the 'element' source to a WebElement and then calls the click() method.
    ---------------------------------------------------------------------------------------------
    Close Browser - Close a browser and all associated windows
    type id: close-browser
    UI group: Selenium
    
    Closes the currently-selected browser by calling driver.quit(). This will close all browser windows associated with that driver and shutdown the driver.
    ...

# How do I configure a step?

A step contains 3 components:

**Type** determines which step type to run. It is required.

**Map of value sources** is the parameter list that controls the behavior of the step or the data the step will operate on. You could think of these as the parameters to a function. These may be required or optional, depending on the step.

**Metadata** contains data that has no effect on the operation of the step. For example, a description to show in the logs instead of the default description. It is optional

# JSON Format Example

In this example, the Store Variable step uses two sources (the name of the variable and the value) and also has a custom description configured.

    {
    "type":"store-variable", 
    "sources": {"name":{"type":"string", "value":"var1"},
                "value":{"type":"integer", "value":0 }},
    "metadata":{ "description":"Initialize the counter" } 
    }


