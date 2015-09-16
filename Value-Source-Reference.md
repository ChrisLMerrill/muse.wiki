# What is a Value Source?

Simply put, a Value Source provides a value to something else.  Sources are used to:
* configure behavior of steps
* configure behavior of other value sources
* pass parameters to a test
* provide default values for test parameters

# What Sources Are Available?

The Muse command-line has a help system to list and describe the available value sources. Start by listing the sources:

    > muse list sources
    Boolean (boolean) true or false
    Concatenate (concatenate) A concatention of the string value of multiple sub-sources.
    Element by CSS Selector (css-selector) Locate a element by CSS Selector
    ...

For each source, the type id is in ()s. You can use the type id with the describe command to get more information about that source:

    > muse describe element-xpath
    Element by XPath - Locate an element by XPath
    type id: element-xpath
    UI group: Element
    
    Locate a WebElement in the current browser window by calling driver.findElement() with Selenium's built-in ByXPath locator.

You can also get the full description of all available sources, by adding the -v (verbose) parameter to the list command: 

    > muse list sources -v
    ---------------------------------------------------------------------------------------------
    Boolean - true or false
    type id: boolean
    UI group: Primitives
    
    A primitive value source that returns true or false.
    ---------------------------------------------------------------------------------------------
    Concatenate - A concatention of the string value of multiple sub-sources.
    type id: concatenate
    
    Returns a string constructed from the sub-source list. For sub-sources that resolve to a non-string value, they will be converted to their string form by calling toString() on the object.^M
    ...


# How do I configure a Value Source?

Every Value Source has a type - a string that uniquely identifies the type of Value Source. 

A Value Source is recursive - which means that it can contain other data sources. In the same way that [[Steps|Step-Reference]] use Value Sources to configure their behavior, Value Sources are configured using other Value Sources.

In addition to the type, each source could contain any, all or none of the following, depending on the type of source:

1. primitive value
1. 'the' singular sub-source
1. a list of sub-sources
1. a map of named sub-sources

The documentation will refer to sub-sources in one of three ways:

1. An unqualified reference to the sub-source implies 'the' singular sub-source, listed #2 above
1. A reference to the source list implies #3 above
1. A mention of the "xyz" source or source "abc" refers to an element of #4 above

The documentation (should) describe which parameters a value source uses and how. If you find that the documentation is not sufficient, please open an issue on it.

# JSON Format Examples

## Primitive value

As simple as it gets, this resolves to a string value:

    {"type":"string", "value":"The quick brown fox..."}

## Singular sub-source

This variable value source uses the singular sub-source to determine the name of the variable to return. In this case, the sub-source is a string source.

    {"type":"variable", "source":{"type":"string", "value":"var1"}}

## Sub-source list

The string concatenation source takes the source list and strings them together:

    {"type":"concatenate", "sourceList":
        [ {"type":"string", "value":"string #1"},
          {"type":"string", "value":"string #2"} ] }

## Sub-source map (named sources)

The less than condition source uses the 'left' and 'right' named sources as its operands:

    {"type":"lessthan": "sourceMap":
        { "left":{"type":"integer", "value":123}
          "right":{"type":"integer", "value":456} } }

