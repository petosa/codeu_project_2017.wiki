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
            "id":1
         },
         "id":-878669134
      },
      "uuid":"1.3416298162",
      "name":"George P. Burdell",
      "creation":{  
         "date":"Apr 11, 2017 4:57:35 AM"
      }
   },
   {  
      "id":{  
         "root":{  
            "id":1
         },
         "id":-1932289030
      },
      "uuid":"1.2362678266",
      "name":"Satya Nadella",
      "creation":{  
         "date":"Apr 11, 2017 4:57:55 AM"
      }
   }
]
```

***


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
   "uuid":"1.2790450468",
   "name":"George P. Burdell",
   "creation":{  
      "date":"Apr 11, 2017 4:37:35 AM"
   }
}
```

***
