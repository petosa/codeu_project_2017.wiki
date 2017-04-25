# GET requests

## ALL_USERS `get`
Fetch an array of all User objects.
#### Headers
* `type` = `ALL_USERS`
#### Response
All User objects in a JSON list.
#### Example Request
```
POST  HTTP/1.1
Host: 127.0.0.1:8000
type: ALL_USERS
```
#### Example Response
```json
[
   {
      "id":{
         "root":{
            "id":16
         },
         "id":-1957095296
      },
      "uuid":"16.2337872000",
      "name":"George P. Burdell",
      "creation":{
         "date":"Apr 20, 2017 4:00:43 AM"
      }
   },
   {
      "id":{
         "root":{
            "id":16
         },
         "id":957731667
      },
      "uuid":"16.957731667",
      "name":"Satya Nadella",
      "creation":{
         "date":"Apr 20, 2017 4:00:53 AM"
      }
   }
]
```

***
## GET_USERS `get`
Fetch an array of User objects given their UUIDs.
#### Headers
* `type` = `GET_USERS`
* `uuids` = [`list`, `of`, `uuids`]
#### Response
User objects in a JSON list. If a provided UUID does not map to a User, it does not contribute to the reponse array.
#### Example Request
```
GET  HTTP/1.1
Host: 127.0.0.1:8000
type: GET_USERS
uuids: [16.957731667]
```
#### Example Response
```json
[
   {
      "id":{
         "root":{
            "id":16
         },
         "id":957731667
      },
      "uuid":"16.957731667",
      "name":"Satya Nadella",
      "creation":{
         "date":"Apr 20, 2017 4:00:53 AM"
      }
   }
]
```
# POST requests
## NEW_USER `post`
Adds a new user to the server.
#### Headers
* `type` = `NEW_USER`
#### Body
The username you want to register as a `raw` body.
#### Response
The new User object in JSON.
#### Example Request
```
POST  HTTP/1.1
Host: 127.0.0.1:8000
type: NEW_USER

George P. Burdell
```
#### Example Response
```json
{  
   "id":{  
      "root":{  
         "id":1
      },
      "id":-1504516828
   },
   "uuid":"16.2790450468",
   "name":"George P. Burdell",
   "creation":{  
      "date":"Apr 11, 2017 4:37:35 AM"
   }
}
```

***

## NEW_CONVERSATION `post`
Adds a new conversation to the server.
#### Headers
* `type` = `NEW_CONVERSATION`
* `owner` = `UUID.as.string`
#### Body
The title of the conversation you want to create as a `raw` body.
#### Response
The new Conversation object in JSON.
#### Example Request
```
POST  HTTP/1.1
Host: 127.0.0.1:8000
owner: 16.4252737730
type: NEW_CONVERSATION

Georgia Tech
```
#### Example Response
```json
{
   "summary":{
      "id":{
         "root":{
            "id":16
         },
         "id":913114604
      },
      "owner":{
         "root":{
            "id":16
         },
         "id":-42229566
      },
      "creation":{
         "date":"Apr 25, 2017 4:26:09 AM"
      },
      "title":"Georgia Tech"
   },
   "id":{
      "root":{
         "id":16
      },
      "id":913114604
   },
   "uuid":"16.913114604",
   "owner":{
      "root":{
         "id":16
      },
      "id":-42229566
   },
   "creation":{
      "date":"Apr 25, 2017 4:26:09 AM"
   },
   "title":"Georgia Tech",
   "users":[

   ],
   "firstMessage":{
      "id":0
   },
   "lastMessage":{
      "id":0
   }
}
```

***