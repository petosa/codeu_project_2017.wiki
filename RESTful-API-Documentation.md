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
		"id": {
			"root": {
				"id": 16,
				"uuid": "16"
			},
			"id": 732592954,
			"uuid": "16.732592954"
		},
		"name": "Satya Nadella",
		"creation": {
			"date": "Apr 26, 2017 5:41:07 PM",
			"unix_date": 1493242867545
		}
	},
	{
		"id": {
			"root": {
				"id": 16,
				"uuid": "16"
			},
			"id": -1782484030,
			"uuid": "16.2512483266"
		},
		"name": "George P. Burdell",
		"creation": {
			"date": "Apr 26, 2017 5:39:08 PM",
			"unix_date": 1493242748383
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
uuids: [16.732592954]
```
#### Example Response
```json
[
	{
		"id": {
			"root": {
				"id": 16,
				"uuid": "16"
			},
			"id": 732592954,
			"uuid": "16.732592954"
		},
		"name": "Satya Nadella",
		"creation": {
			"date": "Apr 26, 2017 5:41:07 PM",
			"unix_date": 1493242867545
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
	"id": {
		"root": {
			"id": 16,
			"uuid": "16"
		},
		"id": -1782484030,
		"uuid": "16.2512483266"
	},
	"name": "George P. Burdell",
	"creation": {
		"date": "Apr 26, 2017 5:39:08 PM",
		"unix_date": 1493242748383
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
	"id": {
		"root": {
			"id": 16,
			"uuid": "16"
		},
		"id": -1274833446,
		"uuid": "16.3020133850"
	},
	"owner": {
		"root": {
			"id": 16,
			"uuid": "16"
		},
		"id": -1782484030,
		"uuid": "16.2512483266"
	},
	"creation": {
		"date": "Apr 26, 2017 5:43:48 PM",
		"unix_date": 1493243028040
	},
	"title": "Georgia Tech",
	"users": [],
	"firstMessage": {
		"id": 0,
		"uuid": "0"
	},
	"lastMessage": {
		"id": 0,
		"uuid": "0"
	}
}
```

***