By installing _TaskTracker_, you agree **to send us changes in code** that you make during problem-solving. 
This plugin **only** tracks changes in the opened documents **created automatically** for the tasks by the plugin. 
The data is sent to our **privately hosted instance of [TaskTracker server](https://github.com/JetBrains-Research/task-tracker-server)**. 
_TaskTracker_ only sends the data when you **press** the **`submit`** button. All data is sent **anonymously**, 
and only includes filenames, source code, and changes. Also, you will need to fill the **survey** about your age, gender, programming experience, and country you are from. 

In addition to _TaskTracker_, [_Activity Tracker_](https://github.com/dkandalov/activity-tracker) plugin is used to track **actions** in the IDE, which are also sent to **our privately hosted server**. This data includes descriptions of actions, user name, project name, and paths to files that were active during each action.

This data will be additionally **anonymized** to form an open dataset with the solutions:
- all comments will be removed from source code;
- all names of variables, types, functions, classes, and other entities will be anonymized;
- _Activity Tracker_ actions will be filtered to include only those that were made during working with task files (automatically created by _TaskTracker_), all paths, project name, and user name will be removed.
