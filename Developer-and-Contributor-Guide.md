# What do I need?

* Git
* Java 8

# How to get it

Clone the Muse repository. The link is on the right side of main page for the Muse project. 

# How to build it

From a command line:

    gradlew build

or

    gradlew.bat build

The correct version of Gradle will be downloaded into the project and used for the build.

# How do I run it?

It is a very standard Gradle Java multi-project, so if you are familiar with Gradle & Java, you already know what to do.

To build Muse, invoke the Gradle wrapper with the `clean` (optional) and `build` tasks:

    gradlew clean build

This will build all 4 sub-projects, build javadoc, run unit tests and assemble the Muse distribution. You will find the output (classes, lib, javadoc, junit report) in the `build` folder of each sub-project. The full distribution is in the top-level build folder.

The `installDist` task will build a distribution and install it in the /build/install folder

    gradlew installDist

From there, you can run `muse` or `muse.bat` from the /bin folder.

# Where is (thing)?

The Muse project is divided into 4 sub-projects:

**core** contains most of the goodies that are not specific to Selenium / WebDriver. This includes project I/O, data models, test runners and events as well as the built-in steps and value sources.

**commandline** contains the launcher for the command-line interface. The individual commands, however, are in their related packages and registered as services that the Launcher finds via the Java Service API.

**selenium** Everything specific to the Selenium 2 / WebDriver APIs.

**seleniumide** contains support for converting SeleniumIDE tests into Muse tests.

#How do I contribute my changes?

Send me a pull request with your changes and new/updated unit tests.