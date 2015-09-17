# Deploying Muse Tests

Muse tests can be easily integrated into your build or CI server. 

1. Download the Muse distribution and unzip it  !!LINK!!
2. Add the Muse /bin folder to your path
3. Run a test suite with either the 'muse' or 'muse.bat' command and the id of the test suite (or the full filename)

For example:

    muse run testsuite.json

If the command is not run from the project folder, you can add the path to the project as a parameter:

    muse run testsuite -p /home/tester/myproject


# Jenkins Example


![Jenkins configurations screenshot](JenkinsExample.png)