# Deploying Muse Tasks

Muse tests can be easily integrated into your build or CI server. 

1. Download the Muse distribution and unzip it  !!LINK!!
2. Add the Muse /bin folder to your path
3. Run a task suite with either the 'muse' or 'muse.bat' command and the id of the task suite (or the full filename)

For example:

    muse run task.json

If the command is not run from the project folder, you can add the path to the project as a parameter:

    muse run tasksuite -p /home/bob/myproject


# Jenkins Example

![Jenkins configurations screenshot](JenkinsExample.png)