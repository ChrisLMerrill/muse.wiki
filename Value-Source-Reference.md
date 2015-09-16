Simply put, a Value Source provides a value to something else.  Sources are used to:
* configure behavior of steps
* pass parameters to a test
* provide default values for test parameters

# Value Source attributes

A Value Source is recursive - which means that it can contain other data sources.

Every Value Source has a type - a string that uniquely identifies the type of Value Source. 

In addition, each source could contain any, all or none of the following, depending on the type of source:
* primitive value
* single sub-source
* list of sub-sources
* map of named sub-sources

Read about the [JSON format](#json) for a value source for more details.

# Value Source Reference Guide

Listed alphabetically by the name displayed in the UI (typically the same as the id).

## Boolean

A simple true/false value.

**Type id:** boolean

**Expression format:** true or false

**Parameters**
* primitive value: JSON true or false

## Concatenate

Concatenates a list of sources into a larger string. Sub-sources that resolve to non-string values will be converted to strings.

**Type id:** concatenate

**Expression format:** {1} + {2} + {3} + ...

**Parameters**
* list of sub-sources

## Equals (=)

Compares two integers or two strings. The result is a boolean.

**Type id:** equals

**Expression format:** {left} = {right} 

**Parameters**
* {left} : the left operand
* {right} : the right operand

## Greater Than (>)

Compares two integers or two strings. The result is a boolean.

**Type id:** greaterthan

**Expression format:** {left} > {right} 

**Parameters**
* {left} : the left operand
* {right} : the right operand

## Integer

A simple integer value.

**Type id:** integer

**Expression format:** 12345

**Parameters**
* primitive value: integer in JSON files, a long in Java

## Less Than (<)

Compares two integers or two strings. The result is a boolean.

**Type id:** lessthan

**Expression format:** {left} < {right} 

**Parameters**
* {left} : the left operand
* {right} : the right operand

## null

A null value.

**Type id:** null

**Expression format:** null

**Parameters**
* primitive value: the null value in JSON, a null reference in Java

## String

A simple string value.

**Type id:** string

**Expression format:** "abcdefghijklmnop"

**Parameters**
* primitive value: string of characters (in editor or JSON format)

# <a name="json">JSON Format</a>

TBD...describe the format
