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

# <a name="json">JSON Format</a>

TBD...describe the format
