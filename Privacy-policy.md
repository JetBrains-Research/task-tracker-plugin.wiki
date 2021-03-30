 Disclaimer for participants in our research only. By installing _TaskTracker plugin_ using <a href="https://github.com/JetBrains-Research/codetracker/releases/tag/1.1">our distribution file</a>, you agree **to send us changes in code** that you make during problem solving. 

TaskTracker plugin tracks changes **only** in the documents it **creates and opens automatically** to solve the tasks. 
The data is sent to our **privately hosted instance of [TaskTracker server](https://github.com/JetBrains-Research/task-tracker-server)**. 
_TaskTracker_ only sends the data when you **click** the **Submit** button. All data is sent **anonymously**, 
and only includes filenames, source code, and changes. Also you will need to fill the **survey** about your age, gender, programming experience, and country you are from. 

In addition to _TaskTracker_, [_Activity Tracker_](https://github.com/dkandalov/activity-tracker) plugin is installed to track **actions** in the IDE, which are also sent to **our privately hosted server**. This data includes descriptions of actions, user name, project name, and paths to files that were active during each action.

This data will be additionally **anonymized** to form an open dataset with the solutions:
- all comments will be removed from source code;
- all names of variables, types, functions, classes, and other entities will be anonymized;
- _Activity Tracker_ actions will be filtered to include only those that were made during working with task files (automatically created by _TaskTracker_); all paths, project name, and user name will be removed.
