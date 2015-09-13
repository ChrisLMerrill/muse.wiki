# Muse test construction set

Muse models and executes tests assembled from individual steps (instead of code). The primary use case is testing web applications by automating a browser via Selenium / WebDriver. However, it is not limited to that use.

If you want to build web automation tests, you should consider building with Muse if you think:
* tests should be developed primarily by testers
* writing code should an occasional option, rather than a constant necessity
* a testing tool should be easy to extend with custom capabilities
* building re-usable test logic aids productivity
* long-term maintenance costs are important
* proprietary data formats and rigid licensing schemes are unacceptable

> Note: The Muse project is in early-access stages...which means it is still in heavy development and has limited coverage of the WebDriver API. See the API Coverage map.  !!!! LINK !!!

## What do I get?

Downloading this project gives you command-line tools for running tests and test suites based on test configuration files that you provide (either hand-built files or the output of other tools, such as the Muse IDE).  !!! LINK !!!

This distribution is also what you want for running tests on your build / CI server.

# How do I get started?

Depends on what you want to do.

## I want to build tests

If you want to build and debug tests in a rich, visual IDE, you should install the (free) Muse IDE, which is built on this project. Take a look at the introduction, here.  !!! LINK !!!

Also, see the [[Step Reference Guide|Step-Reference]] and [[Value Source Reference Guide|Value-Source-Reference]].

If you want to work on the command line and build tests by hand in a text editor:

1. download and unzip this distribution
2. put the /bin folder on your path
3. run muse in the examples folder, like this

> muse run testsuite

## I want to develop custom steps or value sources

Download either this distribution or the Muse IDE and then read the [[Developing Custom Steps|Developing-Custom-Steps]] guide.

## I want to run my tests in our build system, test harness or CI server.

Download this distribution and read the Deploying Muse Tests guide.   !!!! LINK !!!

# How does it work?

## Project Goals

To understand what follows, it is valuable to understand the goals of the project:
* Support higher-level tooling designed to reduce the difficulty of test construction while encouraging re-use and decreasing long-term maintenance cost compared to similar tools (e.g. SeleniumIDE and Selenium Builder)
* Easily extended via Java (and eventually Javascript and other JVM languages)
* Open text formats and file layouts are friendly to version control systems
* Command-line interfaces are compatible with agile processes and continuous-integration build systems
* Free and open with business-friendly Apache2 license

## Tests

Tests are modeled as a series of steps. A step may perform a trivially simple operation, such as incrementing a variable or writing a message to a log. Or it may wrap a lot of functionality, such as starting up an instance of a browser and connecting to it via WebDriver.

This test opens a browser and goes to a URL:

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

That is not very concise, is it? Why would you want to write this instead of a nice, concise, expressive language?  You probably wouldn't. I certainly would not. The format is designed to be flexible, easy to parse and easy to manipulate with other tools, such as automatic test generators or a visual IDE. And human-readable (and fixable) in a pinch. Unless you love working in JSON in a text editor (more power to you!), look to higher-level tools for test development. This is why the Muse IDE exists - to build, execute and debug tests in a rich visual environment. But I digress...back to the description of how the Muse library works. 

> Note: while JSON (via the Jackson library) is the default format, parsing of project resources happens in a extensible factory layer. Support for other formats is expected - for example: CSV or ODS formats for providing test parameters in a row-and-column tabular format.

## Steps

Steps may contain other steps. This allows grouping steps for readability or to create reusable functions (complete with parameter passing and isolated variable scope). It also allows for conditionals and looping.

## Value Sources

Step parameters are provided by one or more value sources. Similar to steps, value sources may be very simple, such as a constant or state variable. Or they invoke more complex logic, such as extracting the source of a web page from WebDriver. In this example, the source for the _condition_ parameter of a _while_ step is a _less than_ condition source, which contains two sub-sources - the _left_ and _right_ operands to the comparison.

    { "step" : { "type": "while",
      "sources": {
        "condition" : { "type": "lessthan",
          "sourceMap": {
            "left":{"type": "variable", "source":{"value": "counter", "type": "string"}},
            "right":{"value": 3, "type": "integer"}
          }
        }
      }
    }

There are a few other test artifacts that must be configured, such as tests, test suites, macros, functions, browser configurations and browser providers. Steps and Value Sources are where you will spend the majority of your time. 

Docs yet to be written will explain those other artifacts...until then, see the examples folder.