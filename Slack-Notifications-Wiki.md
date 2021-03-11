# How to send Slack Notifications

1.	Run the api-mock module in Intellij
2.	Run the notifications module in IntelliJ
3.	Go to <https://localhost:8080/>
4.	Login with username **dojoadmin** and password **dojopass**
5.	Set up a Slack Notification Workspace
    -	Go to <https://api.slack.com/> and sign in
    -	Create new workspace
    -	Go to <https://api.slack.com/apps> and create new app for the workspace
    -	Go to **Add features and functionalities -> Bots -> Review Scopes and Add**
    -	In the **Bot Token Scopes** section add the following Permissions:
        -	channels:manage
        -	channels:read
        -	chat:write
        -	im:write
        -	incoming-webhook
        -	mpim:write
        -	users.profile:read
        -	users:read
        -	users:read.email
        -	users:write
    -	Click on **Reinstall your app** for these changes to take effect
    -	In the **OAuth Tokens & Redirect URLs** section on the same page click **Install to workspace -> Allow**
    -	Go to your Slack workspace and add the bot to the slack channel you want the notifications to be posted in
6.	Copy the **Bot User OAuth Access Token**, paste it in the **Slack token** field in Notification for game web page and specify the slack channel you want the notifications to be posted in
7.	Click **Start Notifications** button
8.	The app creates new event listener(object of class Contest) that is being checked for changes in the leaderboard every five seconds in the LeaderboardNotifierService 
9.	Depending on the notifications level and the event type the app created in slack sends personal notifications or notifications in the public channel of the workspace through the SlackNotificationService
