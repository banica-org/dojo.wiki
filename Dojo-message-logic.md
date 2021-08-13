1. dojo and codenjoy communicate through grpc where codenjoy sends what changes there are in the leaderboard or in the docker events one by one to dojo.

2. If the event is a leaderboard change it gets sent to "LeaderboardNotifierService.class"->"updateLeaderboard" which updates the leaderboard and calls "lookForLeaderboardChanges".

3. "lookForLeaderboardChanges" then takes all the active queries in an h2 database and checks if any of the changed users meet the requirement and through flink logic it is directly done with SQL queries.

4. If there are users who meet the requirement the method "notifyAboutCondition" is called, which notifies the changed participants and the participants/sensei/groups who listen if the
query gets triggered.