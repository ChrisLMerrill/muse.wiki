This table lists the Selenium APIs that need to be supported before Muse is considered to have full coverage of the API. Each section has a % indicating coverage of that section. Sections are listed roughly in order of perceived importance.

|>>> 86%| WebDriver |
| :--: | ------
| X |findElement |
| X |findElements |
| X |getPageSource |
| X |getCurrentUrl |
| X |getTitle |
| X |getWindowHandle |
| |getWindowHandles |
|>>> 100%| Navigate |
| X |get/to(url) |
| X |back |
| X |forward |
| X |refresh |
|>>> 53%| WebElement |
| X |clear |
| X |click |
| |findElement |
| |findElements |
| |getAttribute |
| |getCssValue |
| |getLocation |
| |getSize |
| |getTagName |
| X |getText |
| X |isDisplayed |
| X |isEnabled |
| X |isSelected |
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
|>>>55%|Select |
| |deselectAll |
| X |deselectByIndex |
| X |deselectByValue |
| X |deselectByVisibleText |
| |getAllSelectedOptions |
| |getFirstSelectedOptions |
| |getOptions |
| |isMultiple |
| X |selectByIndex |
| X |selectByValue |
| X |selectByVisibleText |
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
|>>> 80%|Alert |
| X |accept |
| |authenticate |
| X |dismiss |
| X |getText |
| X |sendKeys |
|>>> 60%|Window |
| |getPosition |
| |getSize |
| X |setSize |
| X |setPosition |
| X |maximize |
|>>> 0%|Timeouts |
| |implicitlyWait |
| |pageLoadTimeout |
| |setScriptTimeout |
|>>> 0%|Logs |
| |get |
|>>> 88%|Target (switchTo) |
| |activeElement |
| X |alert |
| X |defaultContent |
| X |frame(i) |
| X |frame(name) |
| X |frame(element) |
| X |parentFrame |
| X |window |
|>>> 0%|Options |
| |addCookies |
| |deleteAllCookies |
| |deleteCookieNamed |
| |getCookieNamed |
| |getCookies |
|>>> 9%|Actions API |
| |ButtonRelease |
| |Click |
| |ClickAndHold |
| |ContextClick |
| |DoubleClick |
| |KeyDown |
| |KeyUp |
| X |MoveMouse |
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
