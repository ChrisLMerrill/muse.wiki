# Muse test construction set

Muse models and executes tests assembled from individual steps (instead of code). The primary use case is testing web applications by automating a browser via Selenium / WebDriver. However, it is not limited to that use.

Top design goals are:
* Increase re-use and decrease long-term maintenance cost compared to similar tools (e.g. SeleniumIDE and Selenium Builder)
* Easy extensibility via Java (and Javascript...soon)
* Open text formats and file layouts are friendly to version control systems
* Command-line interfaces are compatible with agile processes and continuous-integration build systems
* Business-friendly Apache2 license for peace-of-mind

# Modeling test logic

Tests are modeled as a series of steps. A step may perform a very simple step, such as incrementing a variable or writing a message to a log. Or it may wrap a lot of functionality, such as starting up an instance of a browser and connecting to it via WebDriver.

`{
  "type": "steppedtest",
  "step": { "type": "compound",
    "children": [
      { "type": "open-browser",
        "sources": {
          "provider": { "type": "variable", "source": { "value": "provider", "type": "string" } },
          "browser": { "type": "variable", "source": { "value": "browser", "type": "string"} } } },
      { "type": "goto-url",
        "sources": {
          "URL": { "value": "http://www.example.com/", "type": "string" } } },
      { "type": "close-browser"}
    ]
  }
}`

Steps may contain other steps. This allows grouping steps for readability or to create reusable functions (complete with parameter passing and isolated variable scope). It also allows for conditionals and looping.

Steps are configured with one or more value sources. Similar to steps, value sources may be very simple, such as a constant or state variable. They may be complex 
