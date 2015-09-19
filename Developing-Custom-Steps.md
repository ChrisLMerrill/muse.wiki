# Why?

Custom steps are developed to extends Muse with additional capabilities. The only difference between a custom step developed by you (or someone else) and most of the steps included with Muse is that they aren't included with Muse (yet...we encourage contributions of steps that will be useful to others!).

The steps included with Muse do not have any special powers - anything they can do, you can do in your custom steps. Let's take a look.

# Development environment requirements and setup

The examples folder is setup for developing custom steps, complete with Gradle build support. I recommend replicating that in your own project to get started. 

# How to deploy the custom step?

After building, classes that appear in the `(project)/build/classes folder `(and jars in the `(project)/build/lib folder`) will automatically be loaded when Muse opens the project.

Typically you should not include the `build` folder output in your VCS system, but in this case, 

!!TODO!! - what's the most convenient way to deploy?  Don't want to double-load classes from classes folder and jars.

# Examples

The best way to learn how to build a custom step or value source is to look at the source of an existing one that is similar.

For Selenium / WebDriver steps and sources, look in the `selenium` sub-project, in `src/main/java/org/musetest/selenium/`.

For steps and sources not related to Selenium, look in the `core` sub-project, in `src/main/java/org/musetest/builtins`.

Note the extensive use of annotations: These provide seamless, automatic integration to the Muse UI -- command-line output, reports and the Muse IDE.

Be sure to include a unique `@MuseTypeId("...")`. This uniquely identifies your new step or source type within the project. To prevent future collisions with built-in Muse implementations, prefix your IDs with a unique identifier e.g. @MuseTypeId("com.widgetco.MyCustomStep").