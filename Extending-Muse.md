# Why?

Is Muse missing something you need to get your automation working?  No problem...Muse was specifically designed to be easy to extend and automatically load your custom extensions into your projects. Let's take a look.

# Development environment requirements and setup

First, fork the muse-examples project (https://github.com/ChrisLMerrill/muse-examples).

The examples project is setup for developing custom steps, complete with Gradle build support. You can replicate that in your own project.

Run `gradlew build` to build the example extensions.

# How to deploy the custom extension?

After building, classes that appear in the `(project)/build/classes folder `(and jars in the `(project)/build/lib folder`) will automatically be loaded when Muse opens the project.

Typically you should not include the `build` folder output in your VCS system, but in this case, you may want to consider it. If you don't then each user of the project will need to build your custom extensions.

# Examples

The muse-examples project contains an environment for building custom extensions ready to build and deploy. I recommend:

1. run the examples build 
2. change one of the examples, rebuild and run, to ensure your changes are being loaded
3. start writing your own extensions

After you understand the examples, the best way to learn more is to look at the source of existing implementations.

For Selenium / WebDriver steps and sources, look in the `selenium` sub-project, in `src/main/java/org/museautomation/selenium/`.

For steps and sources not related to Selenium, look in the `core` sub-project, in `src/main/java/org/museautomation/builtins`.

Note the extensive use of annotations: These provide seamless, automatic integration into the Muse AutomationFramework -- command-line help, task runner, reports and the Muse IDE.

Be sure to include a unique `@MuseTypeId("...")`. This uniquely identifies your new step or source type within the project. To prevent future collisions with built-in Muse implementations, prefix your IDs with a unique identifier e.g. @MuseTypeId("com.mydomain.MyCustomStep").