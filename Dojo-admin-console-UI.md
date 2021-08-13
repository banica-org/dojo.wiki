1. Run codenjoy and NotifierApplication in dojo.
2. Go to localhost:8090.
3. With this UI you can manipulate what queries are going to get triggered, through what app and for which contest.
4. You can turn on Slack or Email notifications and specify either the Slack token and channel or the Sensei emails.
5. You can also specify which of the provided queries is going to get triggered or if a query isn't needed you can delete it.
6. If there's a query which isn't provided you can click the "Add Request" button which will take you to a customizable query tab where you can specify:
 	*  	 If the query will be for docker events or leaderboard events in the "FROM" section.
 	*  	 What is the condition for the query to be activated in the "WHERE/LIMIT.." section.
 	*  	 Wheather the query will notify the channel/sensei with the checkbox option.
 	* 	 If there will be additional users or groups which will be notified in the autocomplete textfield.
 	*  	 You must provide a description for the query.
 	*  	 A customisable message for the notified people.
7. To start notifications click "Start Notifications".
8. Under the "Listening for events" you will see they are started and you can either edit the listening event or delete it.
