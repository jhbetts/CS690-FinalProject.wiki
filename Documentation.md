# Deployment Documentation
## Prerequisite
[.Net 10.0](https://dotnet.microsoft.com/en-us/download)
## Deployment Instructions
1. Download the most recent [release](https://github.com/jhbetts/CS690-FinalProject/releases).
2. Unzip the downloaded file.
3. Open the extracted file in the terminal.
3. Run `dotnet Game.dll`

# User Documentation
This is a console based application that helps users track and achieve their habit goals. Users can add habits, track their occurrences, and apply this towards a total score. The goal of this application is to help users build good habits and break bad habits by gamifying the process.

## The Actions Menu
The actions menu is your way to interact with the app. Different selections from the Actions Menu will take you to different features within the app.

## Habits

### Adding Habits
To add a new habit, simply select the "Add Habit" menu option. From there you will enter the name of the habit, the goal or limit that you would like to set, and if this is a good or bad habit.

#### Your Score
The goals you give each habit, both "Good" and "Bad" will contribute to your total daily score. "Good" habits start the day with a score of 0, while "Bad" habits start with a score equal to your goal for that habit. For example: if you have a "Good" habit with a goal of 10, and a "Bad" habit with a goal of 2, your will start the day with a score of 2/12.

### Add an Occurrence
To add an occurrence of a habit, select the "Add Occurrence" menu option. From there, arrow to the habit that you would like to add an occurrence of. Adding occurrences of good habits will increase your score, while adding occurrences of bad habits will decrease your score. The only way to get a perfect score is to achieve your goal for all good habits, while having no occurrences of bad habits.

### View Habit Details
To view the details of an existing habit, select the "View Habit Details" menu option. From there, select the habit that you would like to view. The name of the habit, your progress towards its goal/limit, and the good/bad quality of the habit will be displayed.

### Score Details
To view the details of an existing habit, select the "View Score Details" menu option. This page will display your current daily score, as well as the scores for each habit you have added.

### The "scores" file
Each time you close the app, your daily score will be saved to a file called "scores.json", which can be found in the file that you extracted when deploying the app. This file can be opened in text editors or browsers, and will keep a history of your daily score. Only one score exists per day, so if you close the app multiple times per day, the entry for the day will be overwritten with the most recent score.

### Removing Habits
To remove a habit, select the "Remove Habit" menu option. From there, arrow to the habit you would like to remove and press "enter".

## Alerts _New For 3.0.0_
### Creating an alert
To add alerts, select the "Create New Alert" menu option. Next, enter the email that you would like to receive the alerts, and the desired time to send the alerts in 24-hour format. This feature requires that the app is running at the specified time, so it is recommending that the app is run on an always-on device, like a local or cloud server.

### Setting up the service
Email alerts are sent via a third-party SMTP email server. This has been tested using Gmail, and the details on setting that up inside Gmail can be found [here](https://knowledge.workspace.google.com/admin/gmail/send-email-from-a-printer-scanner-or-app) under "Option 2: Send email with the Gmail SMTP server". This feature has been tested with the following settings:
* SMTP Server URL: "smtp.gmail.com"
* SMTP Server Username: your-gmail-address
* SMTP Server Password: app-password-generated-by-gmail
* SMPT Port: 587
* SSL/TSL Required: yes
 
To exit the application, select "Quit" from the main menu, or type ctrl+C at any time.

# Development Documentation
## Pre-requisites
* .Net 10.0 or higher
* Git

## Getting started
Clone the repository with `git clone "https://github.com/jhbetts/CS690-FinalProject.git"` or create a Codespace from the repository home page.

***
To run the app navigate to habit-game/Game and run `dotnet run` in the console.

To test, run `dotnet test` in the console.

