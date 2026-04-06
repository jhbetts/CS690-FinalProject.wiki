# Deployment Documentation
## Prerequisite
[.Net 10.0](https://dotnet.microsoft.com/en-us/download)
## Deployment Instructions
1. From the repository home page, download the most recent release. 
2. Unzip the downloaded file.
3. Open the extracted file in the terminal.
3. Run `dotnet Game.dll`

# User Documentation
This is a console based application that helps users track and achieve their habit goals. Users can add habits, track their occurrences, and apply this towards a total score. The goal of this application is to help users build good habits and break bad habits by gamifying the process.

## Adding Habits
To add a new habit, simply select the "Add Habit" menu option. From there you will enter the name of the habit, the goal or limit that you would like to set, and if this is a good or bad habit.

## Removing Habits
To remove a habit, select the "Remove Habit" menu option. From there, arrow to the habit you would like to remove and press "enter".

## Add Occurrence
To add an occurrence of a habit, select the "Add Occurrence" menu option. From there, arrow to the habit that you would like to add an occurrence of. Adding occurrences of good habits will increase your score, while adding occurrences of bad habits will decrease your score. The only way to get a perfect score is to achieve your goal for all good habits, while having no occurrences of bad habits.

## View Habit Details
To view the details of an existing habit, select the "View Habit Details" menu option. From there, select the habit that you would like to view. The name of the habit, your progress towards its goal/limit, and the good/bad quality of the habit will be displayed.

## Create Alerts
**Alerts are not fully functional at this time. Alerts can be created, but they will not send. Sending alerts will be added in an upcoming update.** To add alerts, select the "Create Alerts" menu option. Next, enter the email that you would like to send alerts from, the email you would like to receive the alerts, and the desired time to send the alerts in 24-hour format. The sending and receiving email are not required to be the same. This feature requires that the app is running at the specified time, so it is recommending that the app is run on an always-on device, like a server.

To exit the application, select "Quit" from the main menu.

# Development Documentation
## Pre-requisites
* .Net 10.0 or higher
* Git

## Getting started
Clone the repository with `git clone "https://github.com/jhbetts/CS690-FinalProject.git"` or create a Codespace from the repository home page.

***
To run the app navigate to habit-game/Game and run `dotnet run` in the console.

To test, run `dotnet test` in the console.

