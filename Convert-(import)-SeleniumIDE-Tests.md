Muse includes a command to convert a SeleniumIDE test into a Muse test. See the [[Selenium IDE Coverage|Selenium+IDE+Coverage]] page for more a list of supported and unsupported commands.

    muse convert SeleniumIDEwork.html
    Conversion successful: SeleniumIDEwork.html ==> C:\MyProject\SeleniumIDEwork.json

If one or more steps could not be converted, you will see something like this:

    Conversion incomplete: SeleniumIDE-test2.html ==> C:\MyProject\SeleniumIDE-test2.json
    7 of 8 steps successfully converted (87%):
      Unable to produce value source for element locator parameter 'cssX=small': clickAndWait, cssX=small, 
    Unsupported commands were converted to steps, but the steps are likely to fail. These must be converted manually.


