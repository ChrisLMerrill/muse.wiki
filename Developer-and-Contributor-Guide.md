# What do I need?

* Git
* Java 8

# How to get it

Clone the Muse repository. The link is on the right size of main page for the Muse project. 

# How to build it

From a command line:

    gradlew build

or

    gradlew.bat build

The correct version of Gradle will be downloaded into the project and used for the build.

# How do I run it?

It is a very standard Gradle Java multi-project, so if you are familiar with Gradle & Java, you already know what to do.

To build Muse:

    gradlew build

The installDist command will build a distribution and install it in the /build/install folder

    gradlew installDist

From there, you can run `muse` or `muse.bat` from the /bin folder.

# Where is XYZ?

The Muse project is divided into 4 sub-projects:

* core
* commandline
* selenium
* seleniumide

Anything specific to Selenium / WebDriver will be in the selenium project.

Support for importing SeleniumIDE tests is in the seleniumide project.

Most everything else is in core.

The commandline project contains support for the CLI, but commands are implemented in their related sub-projects, so you probably won't need to work in commandline.

If you can't find what you need, open an issue and I'll try to answer quickly.