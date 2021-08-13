1. First you need to have the two projects (**dojo **and **codenjoy**), **pgAdmin db**, **postman** and **docker**.
2. You have to make a db called codenjoy in pgAdmin.
3. You start codenjoy.
4. While codenjoy is starting you start dojo's messages module.
5. When codenjoy is fully started you open postman where you need to execute 2 post requests
where you replace every "example" field with data:
	
       5.1) Create player: 
		URL: http://localhost:8080/codenjoy-contest/rest/player/create
		Body(raw):{
    				"id": "1",
    				"readableName": "Example Name",
    				"callbackUrl": "127.0.0.1",
    				"game": "kata",
    				"room": "kata",
    				"score": "0",
    				"save": "{}",
    				"multiplayer": {
        				"type": "kata",
        				"roomSize": "10",
        				"levelsCount": "10"
    					},
    				"hero": {
        				"additionalData": "",
        				"coordinate": {
            					"x": "1",
            					"y": "1"
        				},
        			"multiplayer": "true",
    		    		"level": "0"
    				},
    				"progress": {
       		 			"total": "0",
        				"current": "0",
        				"passed": "0"
    				},
    				"group": [
        				"group"
    				],
    				"registration": {
        				"email": "Example_Email@emails.com",
        				"id": "1",
        				"readableName": "Example Name",
    		    			"approved": "1",
        				"code": "777777777777",
        				"data": "{}",
        				"password": "$2a$10$QO6K8KPKilTPQtea0ckMTeSuzoXopQP.41RuDztMNnotesj1k3Lz.",
        				"roles": [
            					"ROLE_USER"
        				],
        			"gitHubUsername": "example-repo-name"
    				}
			}
		
		5.2)Join player in room:
			URL: http://localhost:8080/codenjoy-contest/rest/room/kata/game/kata/join
			Body(raw):{
        				"email":"Example_Email@emails.com",
        				"id":"1",
        				"readableName":"Example Name",
				        "approved":"1",
				        "code":"777777777777",
				        "data":"{}",
				        "gitHubUsername":"example-repo-name"
				}

6. Then you go to localhost:8090 and there you pick and choose to start which notofications are going to be executed.
7. Lastly to manipulate userpoints you need one more post request in postman:

	7.1) Push event:
		URL:http://localhost:8080/codenjoy-contest/rest/update/example-repo-name/score
		Body(raw): The number of points you want to set.
8. Now you should receive a mail or slack notification if you made the conditions of the queries right.