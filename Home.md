# Muse test construction set

Muse models and executes tests assembled from individual steps (instead of code). The primary use case is testing web applications by automating a browser via Selenium / WebDriver. However, it is not limited to that use.

Top design goals are:
* Increase re-use and decrease long-term maintenance cost compared to similar tools (e.g. SeleniumIDE and Selenium Builder)
* Easy extensibility via Java (and Javascript...soon)
* Open text formats and file layouts are friendly to version control systems
* Command-line interfaces are compatible with agile processes and continuous-integration build systems
* Business-friendly Apache2 license for peace-of-mind

# Modeling test logic

Tests are modeled as a series of steps. A step may perform a trivially simple operations, such as incrementing a variable or writing a message to a log. Or it may wrap a lot of functionality, such as starting up an instance of a browser and connecting to it via WebDriver.

This examples opens a browser and goes to a URL:

    {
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
    }

That is not very concise, is it? Why would you want to write this instead of a nice, concise, expressive language?  You probably wouldn't. I certainly would not. The format is designed to be simple, flexible, easy to parse and easy to manipulate with other tools, such as automatic test generators or a visual IDE. Which is why the Muse IDE exists - to build, execute and debug tests in a rich visual environment. But I digress...back to the description of how it works. 

> Note: while JSON (via the Jackson library) is the default format, parsing of project resources happens in a extensible factory layer. Support for other formats is expected - for example: CSV or ODS formats for providing test parameters in a row-and-column tabular format.

## Steps

Steps may contain other steps. This allows grouping steps for readability or to create reusable functions (complete with parameter passing and isolated variable scope). It also allows for conditionals and looping.

Steps are configured with one or more value sources. Similar to steps, value sources may be very simple, such as a constant or state variable. Or they invoke more complex logic, such as extracting the source of a web page from WebDriver.

## Value Sources

Value sources may wrap primitive values (string, integer, boolean) or logic combined with other sources. In this example, the source for a verify step is a 'less than' condition source, which contains two sub-sources - the left and right operands to the comparison.

    { "step" : { "type": "compound",
      "sources": {
        "condition" : { "type": "lessthan",
          "sourceMap": {
            "left":{"type": "variable", "source":{"value": "counter", "type": "string"}},
            "right":{"value": 3, "type": "integer"}
          }
        }
      }
    }



