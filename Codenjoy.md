##### [Codenjoy project](https://github.com/codenjoyme/codenjoy/)


#### Codenjoy Database

![database schema](https://u.cubeupload.com/dwad22daszcwa/Screenshot2021031812.png)

#### API server

The Codenjoy API server provides REST endpoints for:

<details>
  <summary>
  admin-controller
  </summary>

![admin controller](https://u.cubeupload.com/dwad22daszcwa/91dscreencapturelocalho.jpg)

</details>

<details>
  <summary>
  board-controller
  </summary>

![board controller](https://u.cubeupload.com/dwad22daszcwa/614screencapturelocalho.jpg)

</details>


<details>
  <summary>
  game-controller
  </summary>

![game controller](https://u.cubeupload.com/dwad22daszcwa/64bscreencapturelocalho.jpg)

</details>

<details>
  <summary>
  chat-controller
  </summary>

![chat controller](https://u.cubeupload.com/dwad22daszcwa/6b6screencapturelocalho.jpg)

</details>

<details>
  <summary>
  registration-controller
  </summary>

![registration controller](https://u.cubeupload.com/dwad22daszcwa/45dscreencapturelocalho.jpg)

</details>


</details>

<details>
  <summary>
  room-controller
  </summary>

![room controller](https://u.cubeupload.com/dwad22daszcwa/7dascreencapturelocalho.jpg)

</details>


</details>

<details>
  <summary>
  settings-controller
  </summary>

![settings controller](https://u.cubeupload.com/dwad22daszcwa/screencapturelocalho.jpg)

</details>



To view the endpoints in depth, you can visit https://editor.swagger.io/ and paste the code below:

<details>
  <summary>
  swagger.json export file

  </summary>

```
{
  "swagger": "2.0",
  "info": {
    "description": "Api Documentation",
    "version": "1.0",
    "title": "Api Documentation",
    "termsOfService": "urn:tos",
    "contact": {},
    "license": {
      "name": "Apache 2.0",
      "url": "http://www.apache.org/licenses/LICENSE-2.0"
    }
  },
  "host": "localhost:8080",
  "basePath": "/codenjoy-contest",
  "tags": [
    {
      "name": "rest-admin-controller",
      "description": "Rest Admin Controller"
    },
    {
      "name": "rest-board-controller",
      "description": "Rest Board Controller"
    },
    {
      "name": "rest-chat-controller",
      "description": "Rest Chat Controller"
    },
    {
      "name": "rest-game-controller",
      "description": "Rest Game Controller"
    },
    {
      "name": "rest-registration-controller",
      "description": "Rest Registration Controller"
    },
    {
      "name": "rest-room-controller",
      "description": "Rest Room Controller"
    },
    {
      "name": "rest-settings-controller",
      "description": "Rest Settings Controller"
    }
  ],
  "paths": {
    "/rest/admin/errors": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "getTickets",
        "operationId": "getTicketsUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "ticket",
            "in": "query",
            "description": "ticket",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object",
              "additionalProperties": {
                "type": "object",
                "additionalProperties": {
                  "type": "object"
                }
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/game/enabled/{enabled}": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "startStopGame",
        "operationId": "startStopGameUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "enabled",
            "in": "path",
            "description": "enabled",
            "required": true,
            "type": "boolean"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/info": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "getInfoLogs",
        "operationId": "getInfoLogsUsingGET",
        "produces": [
          "*/*"
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object",
              "additionalProperties": {
                "type": "string"
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/player/all/groups": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "getPlayersGroups",
        "operationId": "getPlayersGroupsUsingGET",
        "produces": [
          "*/*"
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object",
              "additionalProperties": {
                "type": "array",
                "items": {
                  "type": "array",
                  "items": {
                    "type": "string"
                  }
                }
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/player/all/info": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "getPlayersForMigrate",
        "operationId": "getPlayersForMigrateUsingGET",
        "produces": [
          "*/*"
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "array",
              "items": {
                "$ref": "#/definitions/PlayerDetailInfo"
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/player/all/scores": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "getPlayersScores",
        "operationId": "getPlayersScoresUsingGET",
        "produces": [
          "*/*"
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/player/{player}/remove": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "removeUser",
        "operationId": "removeUserUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "player",
            "in": "path",
            "description": "player",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/room/{room}/gameOver/{player}": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "gameOver",
        "operationId": "gameOverUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "player",
            "in": "path",
            "description": "player",
            "required": true,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/room/{room}/gameOverAll": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "gameOverAll",
        "operationId": "gameOverAllUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/room/{room}/load/{player}": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "load",
        "operationId": "loadUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "player",
            "in": "path",
            "description": "player",
            "required": true,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/room/{room}/pause": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "getEnabled",
        "operationId": "getEnabledUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/room/{room}/pause/{enabled}": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "setEnabled",
        "operationId": "setEnabledUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "enabled",
            "in": "path",
            "description": "enabled",
            "required": true,
            "type": "boolean"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/room/{room}/reload": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "reload",
        "operationId": "reloadUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/room/{room}/saveAll": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "saveAll",
        "operationId": "saveAllUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/room/{room}/scores/clear": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "cleanScores",
        "operationId": "cleanScoresUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/room/{room}/scores/{player}/set/{score}": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "setScores",
        "operationId": "setScoresUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "player",
            "in": "path",
            "description": "player",
            "required": true,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "name": "score",
            "in": "path",
            "description": "score",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/room/{room}/settings/{game}": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "getSettings",
        "operationId": "getSettingsUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "game",
            "in": "path",
            "description": "game",
            "required": true,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "$ref": "#/definitions/PParameters"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      },
      "post": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "setSettings",
        "operationId": "setSettingsUsingPOST",
        "consumes": [
          "application/json"
        ],
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "game",
            "in": "path",
            "description": "game",
            "required": true,
            "type": "string"
          },
          {
            "in": "body",
            "name": "input",
            "description": "input",
            "required": true,
            "schema": {
              "$ref": "#/definitions/PParameters"
            }
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK"
          },
          "201": {
            "description": "Created"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/scores/clear": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "clearAllScores",
        "operationId": "clearAllScoresUsingGET",
        "produces": [
          "*/*"
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/admin/version": {
      "get": {
        "tags": [
          "rest-admin-controller"
        ],
        "summary": "version",
        "operationId": "versionUsingGET",
        "produces": [
          "*/*"
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "string"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/chat/{room}/messages": {
      "get": {
        "tags": [
          "rest-chat-controller"
        ],
        "summary": "getMessages",
        "operationId": "getMessagesUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "accountNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "accountNonLocked",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "afterId",
            "in": "query",
            "description": "afterId",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "approved",
            "in": "query",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "attributes",
            "in": "query",
            "required": false,
            "type": "object"
          },
          {
            "name": "beforeId",
            "in": "query",
            "description": "beforeId",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "code",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "count",
            "in": "query",
            "description": "count",
            "required": false,
            "type": "integer",
            "default": 10,
            "format": "int32"
          },
          {
            "name": "credentialsNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "data",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "email",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "enabled",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "id",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "inclusive",
            "in": "query",
            "description": "inclusive",
            "required": false,
            "type": "boolean",
            "default": false
          },
          {
            "name": "name",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "password",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "readableName",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "name": "username",
            "in": "query",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      },
      "post": {
        "tags": [
          "rest-chat-controller"
        ],
        "summary": "postMessage",
        "operationId": "postMessageUsingPOST",
        "consumes": [
          "application/json"
        ],
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "accountNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "accountNonLocked",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "approved",
            "in": "query",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "attributes",
            "in": "query",
            "required": false,
            "type": "object"
          },
          {
            "name": "code",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "credentialsNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "data",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "email",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "enabled",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "id",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "in": "body",
            "name": "message",
            "description": "message",
            "required": true,
            "schema": {
              "$ref": "#/definitions/PMessageShort"
            }
          },
          {
            "name": "name",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "password",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "readableName",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "name": "username",
            "in": "query",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object"
            }
          },
          "201": {
            "description": "Created"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/chat/{room}/messages/{id}": {
      "get": {
        "tags": [
          "rest-chat-controller"
        ],
        "summary": "getMessage",
        "operationId": "getMessageUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "accountNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "accountNonLocked",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "approved",
            "in": "query",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "attributes",
            "in": "query",
            "required": false,
            "type": "object"
          },
          {
            "name": "code",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "credentialsNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "data",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "email",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "enabled",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "id",
            "in": "path",
            "description": "id",
            "required": true,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "id",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "name",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "password",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "readableName",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "name": "username",
            "in": "query",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      },
      "delete": {
        "tags": [
          "rest-chat-controller"
        ],
        "summary": "deleteMessage",
        "operationId": "deleteMessageUsingDELETE",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "accountNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "accountNonLocked",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "approved",
            "in": "query",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "attributes",
            "in": "query",
            "required": false,
            "type": "object"
          },
          {
            "name": "code",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "credentialsNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "data",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "email",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "enabled",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "id",
            "in": "path",
            "description": "id",
            "required": true,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "id",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "name",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "password",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "readableName",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "name": "username",
            "in": "query",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object"
            }
          },
          "204": {
            "description": "No Content"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          }
        },
        "deprecated": false
      }
    },
    "/rest/chat/{room}/messages/{id}/replies": {
      "get": {
        "tags": [
          "rest-chat-controller"
        ],
        "summary": "getMessagesForTopic",
        "operationId": "getMessagesForTopicUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "accountNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "accountNonLocked",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "approved",
            "in": "query",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "attributes",
            "in": "query",
            "required": false,
            "type": "object"
          },
          {
            "name": "code",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "credentialsNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "data",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "email",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "enabled",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "id",
            "in": "path",
            "description": "id",
            "required": true,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "id",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "name",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "password",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "readableName",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "name": "username",
            "in": "query",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      },
      "post": {
        "tags": [
          "rest-chat-controller"
        ],
        "summary": "postMessageForTopic",
        "operationId": "postMessageForTopicUsingPOST",
        "consumes": [
          "application/json"
        ],
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "accountNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "accountNonLocked",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "approved",
            "in": "query",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "attributes",
            "in": "query",
            "required": false,
            "type": "object"
          },
          {
            "name": "code",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "credentialsNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "data",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "email",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "enabled",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "id",
            "in": "path",
            "description": "id",
            "required": true,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "id",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "in": "body",
            "name": "message",
            "description": "message",
            "required": true,
            "schema": {
              "$ref": "#/definitions/PMessageShort"
            }
          },
          {
            "name": "name",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "password",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "readableName",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "name": "username",
            "in": "query",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object"
            }
          },
          "201": {
            "description": "Created"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/context": {
      "get": {
        "tags": [
          "rest-board-controller"
        ],
        "summary": "getContext",
        "operationId": "getContextUsingGET",
        "produces": [
          "*/*"
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "string"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/sprites": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "allSprites",
        "operationId": "allSpritesUsingGET",
        "produces": [
          "*/*"
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object",
              "additionalProperties": {
                "type": "array",
                "items": {
                  "type": "string"
                }
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/sprites/alphabet": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "spritesAlphabet",
        "operationId": "spritesAlphabetUsingGET",
        "produces": [
          "*/*"
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "string"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/ws/url": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "ws",
        "operationId": "wsUsingGET",
        "produces": [
          "*/*"
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "string"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/{game}/players": {
      "get": {
        "tags": [
          "rest-registration-controller"
        ],
        "summary": "getGamePlayers",
        "operationId": "getGamePlayersUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "game",
            "in": "path",
            "description": "game",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "array",
              "items": {
                "$ref": "#/definitions/PlayerInfo"
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/{game}/scores": {
      "get": {
        "tags": [
          "rest-board-controller"
        ],
        "summary": "getPlayersScoresForGame",
        "operationId": "getPlayersScoresForGameUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "game",
            "in": "path",
            "description": "game",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "array",
              "items": {
                "$ref": "#/definitions/PScoresOf"
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/{name}/client/url": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "client",
        "operationId": "clientUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "name",
            "in": "path",
            "description": "name",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "string"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/{name}/exists": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "exists",
        "operationId": "existsUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "name",
            "in": "path",
            "description": "name",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/{name}/help/url": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "help",
        "operationId": "helpUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "name",
            "in": "path",
            "description": "name",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "string"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/{name}/sprites/exists": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "isGraphic",
        "operationId": "isGraphicUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "name",
            "in": "path",
            "description": "name",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/{name}/sprites/names": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "spritesNames",
        "operationId": "spritesNamesUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "name",
            "in": "path",
            "description": "name",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/{name}/sprites/url": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "spritesUrl",
        "operationId": "spritesUrlUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "name",
            "in": "path",
            "description": "name",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "string"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/{name}/sprites/values": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "spritesValues",
        "operationId": "spritesValuesUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "name",
            "in": "path",
            "description": "name",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/game/{name}/{room}/info": {
      "get": {
        "tags": [
          "rest-game-controller"
        ],
        "summary": "type",
        "operationId": "typeUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "name",
            "in": "path",
            "description": "name",
            "required": true,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "$ref": "#/definitions/PGameTypeInfo"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/player/create": {
      "post": {
        "tags": [
          "rest-registration-controller"
        ],
        "summary": "createPlayer",
        "operationId": "createPlayerUsingPOST",
        "consumes": [
          "application/json"
        ],
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "in": "body",
            "name": "player",
            "description": "player",
            "required": true,
            "schema": {
              "$ref": "#/definitions/PlayerDetailInfo"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "string"
            }
          },
          "201": {
            "description": "Created"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/player/{player}/check/{code}": {
      "get": {
        "tags": [
          "rest-registration-controller"
        ],
        "summary": "checkUserLogin",
        "operationId": "checkUserLoginUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "code",
            "in": "path",
            "description": "code",
            "required": true,
            "type": "string"
          },
          {
            "name": "player",
            "in": "path",
            "description": "player",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/player/{player}/exists": {
      "get": {
        "tags": [
          "rest-registration-controller"
        ],
        "summary": "isPlayerExists",
        "operationId": "isPlayerExistsUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "player",
            "in": "path",
            "description": "player",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/player/{player}/log/{time}": {
      "get": {
        "tags": [
          "rest-board-controller"
        ],
        "summary": "changeLevel",
        "operationId": "changeLevelUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "player",
            "in": "path",
            "description": "player",
            "required": true,
            "type": "string"
          },
          {
            "name": "time",
            "in": "path",
            "description": "time",
            "required": true,
            "type": "integer",
            "format": "int64"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "array",
              "items": {
                "$ref": "#/definitions/BoardLog"
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/player/{player}/{code}/level/{level}": {
      "get": {
        "tags": [
          "rest-board-controller"
        ],
        "summary": "changeLevel",
        "operationId": "changeLevelUsingGET_1",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "code",
            "in": "path",
            "description": "code",
            "required": true,
            "type": "string"
          },
          {
            "name": "level",
            "in": "path",
            "description": "level",
            "required": true,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "player",
            "in": "path",
            "description": "player",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/player/{player}/{code}/reset": {
      "get": {
        "tags": [
          "rest-board-controller"
        ],
        "summary": "reset",
        "operationId": "resetUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "code",
            "in": "path",
            "description": "code",
            "required": true,
            "type": "string"
          },
          {
            "name": "player",
            "in": "path",
            "description": "player",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/player/{player}/{code}/wantsToPlay/{game}/{room}": {
      "get": {
        "tags": [
          "rest-board-controller"
        ],
        "summary": "playerWantsToPlay",
        "operationId": "playerWantsToPlayUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "code",
            "in": "path",
            "description": "code",
            "required": true,
            "type": "string"
          },
          {
            "name": "game",
            "in": "path",
            "description": "game",
            "required": true,
            "type": "string"
          },
          {
            "name": "player",
            "in": "path",
            "description": "player",
            "required": true,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "$ref": "#/definitions/PPlayerWantsToPlay"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/room/{room}/game/{game}/join": {
      "get": {
        "tags": [
          "rest-room-controller"
        ],
        "summary": "joinPlayerInRoom",
        "operationId": "joinPlayerInRoomUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "accountNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "accountNonLocked",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "approved",
            "in": "query",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "attributes",
            "in": "query",
            "required": false,
            "type": "object"
          },
          {
            "name": "code",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "credentialsNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "data",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "email",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "enabled",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "game",
            "in": "path",
            "description": "game",
            "required": true,
            "type": "string"
          },
          {
            "name": "id",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "name",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "password",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "readableName",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "name": "username",
            "in": "query",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "$ref": "#/definitions/PlayerId"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/room/{room}/joined": {
      "get": {
        "tags": [
          "rest-room-controller"
        ],
        "summary": "isPlayerInRoom",
        "operationId": "isPlayerInRoomUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "accountNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "accountNonLocked",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "approved",
            "in": "query",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "attributes",
            "in": "query",
            "required": false,
            "type": "object"
          },
          {
            "name": "code",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "credentialsNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "data",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "email",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "enabled",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "id",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "name",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "password",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "readableName",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "name": "username",
            "in": "query",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/room/{room}/leave": {
      "get": {
        "tags": [
          "rest-room-controller"
        ],
        "summary": "leavePlayerFromRoom",
        "operationId": "leavePlayerFromRoomUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "accountNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "accountNonLocked",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "approved",
            "in": "query",
            "required": false,
            "type": "integer",
            "format": "int32"
          },
          {
            "name": "attributes",
            "in": "query",
            "required": false,
            "type": "object"
          },
          {
            "name": "code",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "credentialsNonExpired",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "data",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "email",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "enabled",
            "in": "query",
            "required": false,
            "type": "boolean"
          },
          {
            "name": "id",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "name",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "password",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "readableName",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "name": "username",
            "in": "query",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/room/{room}/player/{playerId}/joined": {
      "get": {
        "tags": [
          "rest-room-controller"
        ],
        "summary": "isPlayerInRoom",
        "operationId": "isPlayerInRoomUsingGET_1",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "playerId",
            "in": "path",
            "description": "playerId",
            "required": true,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "boolean"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/room/{room}/scores": {
      "get": {
        "tags": [
          "rest-board-controller"
        ],
        "summary": "getPlayersScoresForRoom",
        "operationId": "getPlayersScoresForRoomUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "array",
              "items": {
                "$ref": "#/definitions/PScoresOf"
              }
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/settings/{game}/{room}/{key}": {
      "get": {
        "tags": [
          "rest-settings-controller"
        ],
        "summary": "get",
        "operationId": "getUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "game",
            "in": "path",
            "description": "game",
            "required": true,
            "type": "string"
          },
          {
            "name": "key",
            "in": "path",
            "description": "key",
            "required": true,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "string"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      },
      "post": {
        "tags": [
          "rest-settings-controller"
        ],
        "summary": "set",
        "operationId": "setUsingPOST",
        "consumes": [
          "application/json"
        ],
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "game",
            "in": "path",
            "description": "game",
            "required": true,
            "type": "string"
          },
          {
            "name": "key",
            "in": "path",
            "description": "key",
            "required": true,
            "type": "string"
          },
          {
            "name": "room",
            "in": "path",
            "description": "room",
            "required": true,
            "type": "string"
          },
          {
            "in": "body",
            "name": "value",
            "description": "value",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "string"
            }
          },
          "201": {
            "description": "Created"
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    },
    "/rest/{game}/status": {
      "get": {
        "tags": [
          "rest-board-controller"
        ],
        "summary": "checkGameIsActive",
        "operationId": "checkGameIsActiveUsingGET",
        "produces": [
          "*/*"
        ],
        "parameters": [
          {
            "name": "game",
            "in": "path",
            "description": "game",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object"
            }
          },
          "401": {
            "description": "Unauthorized"
          },
          "403": {
            "description": "Forbidden"
          },
          "404": {
            "description": "Not Found"
          }
        },
        "deprecated": false
      }
    }
  },
  "definitions": {
    "BoardLog": {
      "type": "object",
      "properties": {
        "board": {
          "type": "string"
        },
        "command": {
          "type": "string"
        },
        "game": {
          "type": "string"
        },
        "message": {
          "type": "string"
        },
        "playerId": {
          "type": "string"
        },
        "score": {
          "type": "object"
        },
        "time": {
          "type": "integer",
          "format": "int64"
        }
      },
      "title": "BoardLog"
    },
    "MultiplayerType": {
      "type": "object",
      "properties": {
        "disposable": {
          "type": "boolean"
        },
        "levels": {
          "type": "boolean"
        },
        "levelsCount": {
          "type": "integer",
          "format": "int32"
        },
        "multiplayer": {
          "type": "boolean"
        },
        "multiple": {
          "type": "boolean"
        },
        "quadro": {
          "type": "boolean"
        },
        "roomSize": {
          "type": "integer",
          "format": "int32"
        },
        "single": {
          "type": "boolean"
        },
        "singleplayer": {
          "type": "boolean"
        },
        "team": {
          "type": "boolean"
        },
        "tournament": {
          "type": "boolean"
        },
        "training": {
          "type": "boolean"
        },
        "triple": {
          "type": "boolean"
        },
        "type": {
          "type": "string"
        }
      },
      "title": "MultiplayerType"
    },
    "PGameTypeInfo": {
      "type": "object",
      "properties": {
        "boardSize": {
          "type": "integer",
          "format": "int32"
        },
        "clientUrl": {
          "type": "string"
        },
        "helpUrl": {
          "type": "string"
        },
        "info": {
          "type": "string"
        },
        "multiplayerType": {
          "$ref": "#/definitions/MultiplayerType"
        },
        "parameters": {
          "type": "array",
          "items": {
            "$ref": "#/definitions/PParameter"
          }
        },
        "room": {
          "type": "string"
        },
        "sprites": {
          "$ref": "#/definitions/PSprites"
        },
        "version": {
          "type": "string"
        },
        "wsUrl": {
          "type": "string"
        }
      },
      "title": "PGameTypeInfo"
    },
    "PHeroData": {
      "type": "object",
      "properties": {
        "additionalData": {
          "type": "object"
        },
        "coordinate": {
          "$ref": "#/definitions/PointImpl"
        },
        "level": {
          "type": "integer",
          "format": "int32"
        },
        "multiplayer": {
          "type": "boolean"
        }
      },
      "title": "PHeroData"
    },
    "PLevelProgress": {
      "type": "object",
      "properties": {
        "current": {
          "type": "integer",
          "format": "int32"
        },
        "passed": {
          "type": "integer",
          "format": "int32"
        },
        "total": {
          "type": "integer",
          "format": "int32"
        },
        "valid": {
          "type": "boolean"
        }
      },
      "title": "PLevelProgress"
    },
    "PMessageShort": {
      "type": "object",
      "properties": {
        "text": {
          "type": "string"
        }
      },
      "title": "PMessageShort"
    },
    "PMuptiplayerType": {
      "type": "object",
      "properties": {
        "levelsCount": {
          "type": "integer",
          "format": "int32"
        },
        "roomSize": {
          "type": "integer",
          "format": "int32"
        },
        "type": {
          "type": "string"
        }
      },
      "title": "PMuptiplayerType"
    },
    "PParameter": {
      "type": "object",
      "properties": {
        "def": {
          "type": "string"
        },
        "multiline": {
          "type": "boolean"
        },
        "name": {
          "type": "string"
        },
        "options": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "type": {
          "type": "string"
        },
        "value": {
          "type": "string"
        },
        "valueType": {
          "type": "string"
        }
      },
      "title": "PParameter"
    },
    "PParameters": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "array",
          "items": {
            "$ref": "#/definitions/PParameter"
          }
        }
      },
      "title": "PParameters"
    },
    "PPlayerWantsToPlay": {
      "type": "object",
      "properties": {
        "alphabet": {
          "type": "string"
        },
        "context": {
          "type": "string"
        },
        "gameType": {
          "$ref": "#/definitions/PGameTypeInfo"
        },
        "players": {
          "type": "array",
          "items": {
            "$ref": "#/definitions/PlayerInfo"
          }
        },
        "registered": {
          "type": "boolean"
        },
        "sprites": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "title": "PPlayerWantsToPlay"
    },
    "PScoresOf": {
      "type": "object",
      "properties": {
        "id": {
          "type": "string"
        },
        "name": {
          "type": "string"
        },
        "score": {
          "type": "integer",
          "format": "int32"
        }
      },
      "title": "PScoresOf"
    },
    "PSprites": {
      "type": "object",
      "properties": {
        "alphabet": {
          "type": "string"
        },
        "names": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "url": {
          "type": "string"
        },
        "values": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "title": "PSprites"
    },
    "PUser": {
      "type": "object",
      "properties": {
        "approved": {
          "type": "integer",
          "format": "int32"
        },
        "code": {
          "type": "string"
        },
        "data": {
          "type": "string"
        },
        "email": {
          "type": "string"
        },
        "id": {
          "type": "string"
        },
        "password": {
          "type": "string"
        },
        "readableName": {
          "type": "string"
        },
        "roles": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "title": "PUser"
    },
    "PlayerDetailInfo": {
      "type": "object",
      "properties": {
        "callbackUrl": {
          "type": "string"
        },
        "game": {
          "type": "string"
        },
        "group": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "hero": {
          "$ref": "#/definitions/PHeroData"
        },
        "id": {
          "type": "string"
        },
        "multiplayer": {
          "$ref": "#/definitions/PMuptiplayerType"
        },
        "progress": {
          "$ref": "#/definitions/PLevelProgress"
        },
        "readableName": {
          "type": "string"
        },
        "registration": {
          "$ref": "#/definitions/PUser"
        },
        "room": {
          "type": "string"
        },
        "save": {
          "type": "string"
        },
        "score": {
          "type": "string"
        }
      },
      "title": "PlayerDetailInfo"
    },
    "PlayerId": {
      "type": "object",
      "properties": {
        "code": {
          "type": "string"
        },
        "id": {
          "type": "string"
        }
      },
      "title": "PlayerId"
    },
    "PlayerInfo": {
      "type": "object",
      "properties": {
        "callbackUrl": {
          "type": "string"
        },
        "code": {
          "type": "string"
        },
        "gameType": {
          "type": "string"
        },
        "id": {
          "type": "string"
        },
        "readableName": {
          "type": "string"
        },
        "score": {
          "type": "string"
        }
      },
      "title": "PlayerInfo"
    },
    "PointImpl": {
      "type": "object",
      "properties": {
        "x": {
          "type": "integer",
          "format": "int32"
        },
        "y": {
          "type": "integer",
          "format": "int32"
        }
      },
      "title": "PointImpl"
    }
  }
}
```

</details>


