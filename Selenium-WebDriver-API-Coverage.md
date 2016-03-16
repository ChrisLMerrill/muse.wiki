This table lists the Selenium APIs that need to be supported before Muse is considered to have full coverage of the API. Each section has a % indicating coverage of that section. Sections are listed roughly in order of perceived importance.

|>>> 57%| WebDriver |
| :--: | ------
| X |findElement |
| |findElements |
| X |getPageSource |
| X |getCurrentUrl |
| X |getTitle |
| |getWindowHandle |
| |getWindowHandles |
|>>> 25%| Navigate |
| X |get/to(url) |
| |back |
| |forward |
| |refresh |
|>>> 40%| WebElement |
| X |clear |
| X |click |
| |findElement |
| |findElements |
| |getAttribute |
| |getCssValue |
| |getLocation |
| |getSize |
| |getTagName |
| |getText |
| X |isDisplayed |
| X |isEnabled |
| |isSelected |
| X |sendKeys |
| X |submit |
|>>> 57%|By |
| |ClassName |
| X |CssSelector |
| X |Id |
| X |LinkText |
| X |Name |
| |PartialLinkText |
| |TagName |
| X |XPath |
|>>> 0%|Select |
| |deselectAll |
| |deselectByIndex |
| |deselectByValue |
| |deselectByVisibleText |
| |getAllSelectedOptions |
| |getFirstSelectedOptions |
| |getOptions |
| |isMultiple |
| |selectByIndex |
| |selectByValue |
| |selectByVisibleText |
|>>> 0%|Expected Conditions |
| |alertIsPresent |
| |elementSelectionStateToBe |
| |elementToBeClickable |
| |elementToBeSelected |
| |frameToBeAvailable |
| |invisibilityOf |
| |not |
| |presenceOfAllElements |
| |presenceOfElement |
| |refreshed |
| |stalenessOf |
| |textToBePresentInElement |
| |textToBePresentInElementValue |
| |titleContains |
| |titleIs |
| |visibilityOf |
| |visibilityOfAllElements |
|>>> 0%|Alert |
| |accept |
| |authenticate |
| |dismiss |
| |getText |
| |sendKeys |
|>>> 0%|Window |
| |getPosition |
| |getSize |
| |setSize |
| |setPosition |
| |maximize |
|>>> 0%|Timeouts |
| |implicitlyWait |
| |pageLoadTimeout |
| |setScriptTimeout |
|>>> 0%|Logs |
| |get |
|>>> 0%|Target (switchTo) |
| |activeElement |
| |alert |
| |defaultContent |
| |frame(i) |
| |frame(name) |
| |frame(element) |
| |parentFrame |
| |window |
|>>> 0%|Options |
| |addCookies |
| |deleteAllCookies |
| |deleteCookieNamed |
| |getCookieNamed |
| |getCookies |
|>>> 0%|Actions API |
| |ButtonRelease |
| |Click |
| |ClickAndHold |
| |ContextClick |
| |DoubleClick |
| |KeyDown |
| |KeyUp |
| |MoveMouse |
| |MoveToOffset |
| |Pause |
| |SendKeys |
|>>> 0%|Touch |
| |doubleTap |
| |down |
| |flick |
| |longPress |
| |move |
| |scroll(coordinates) |
| |scroll(offset) |
| |singleTap |
| |up |
