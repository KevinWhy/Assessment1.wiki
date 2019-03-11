# Page Contents
* [Running the REST API](#running-the-rest-api)
* [REST API Endpoints](#rest-api-endpoints)
    * [Notes Collection Endpoint](#notes-collection-endpoint)
        * [GET List of Notes](#get-list-of-notes)
            * [Filtering List with Queries](#filtering-list-with-queries)
        * [POST a New Note](#post-a-new-note)
    * [Specific Note Endpoint](#specific-noteendpoint)
        * [GET Specific Note](#get-specific-note)
        * [PUT Specific Note](#put-specific-note)
        * [PATCH Specific Note](#patch-specific-note)
        * [DELETE Specific Note](#delete-specific-note)

# Running the REST API
Run MySQL, add the user, build the jar, & run the jar. <TODO: Actual instructions>

# REST API Endpoints

**Note:** When the app is run, the full path to the endpoints will be `http://localhost/api/notes/*`, where `*` is the rest of the URL.
- However, since the server & port may be changed via a config file, the documentation will omit the first part of the URL: `http://localhost`

## Notes Collection Endpoint
This endpoint, located at `/api/notes/`, runs operations on multiple notes.

It's also used to create new notes.

### GET List of Notes
Send a GET request to receive an array of all the notes in the database.

**Example Request:**
```
curl -X GET \
  http://localhost/api/notes/
```

**Example Response:**
```
HTTP Status Code = 200 OK
Response Body:
[
    {
        "id": 1,
        "body": "apple pie"
    },
    {
        "id": 2,
        "body": "Quench aPPLe Slam"
    },
    {
        "id": 4,
        "body": "Milk"
    },
    {
        "id": 5,
        "body": "milk tea"
    }
]
```

#### Filtering List with Queries
You can also request only notes that contain a specific string via a query parameter:
"query"

**Example Request:**
```
curl -X GET \
  'http://localhost/api/notes/?query=Apple'
```

**Example Response:**
```
HTTP Status Code = 200 OK
Response Body:
[
    {
        "id": 1,
        "body": "apple pie"
    },
    {
        "id": 2,
        "body": "Quench aPPLe Slam"
    }
]
```

- Notice: The query is case-insensitive, so notes containing "apple" and "aPPLe" are also returned.

### POST a New Note
Send a POST request with the new note as the body to store that note in the database.

**Example Request:**
```
curl -X POST \
  http://localhost/api/notes/ \
  -H 'Content-Type: application/json' \
  -d '{
	"body": "Printing Parchment"
}'
```

**Example Response:**
```
HTTP Status Code = 201 Created
Response Body:
<Nothing in the body>
```

## Specific Note Endpoint:
This endpoint, located at `/api/notes/{id}/`, runs operations on
the note with the specified id.

### GET Specific Note
Send a GET request to get all the information on the note specified.

**Example Request:**
```
curl -X GET \
  http://localhost/api/notes/1
```

**Example Response:**
```
HTTP Status Code = 200 OK
Response Body:
{
    "id": 1,
    "body": "apple pie"
}
```

### PUT Specific Note
Send a PUT request to replace the specified note in the database.

**Note:** If the request isn't formatted correctly, the note will NOT be changed.

**Example Request:**
```
curl -X PUT \
  http://localhost/api/notes/5 \
  -H 'Content-Type: application/json' \
  -d '{
	"body": "royal milk tea"
}'
```

**Example Response:**
```
HTTP Status Code = 200 OK
Response Body:
{
    "id": 5,
    "body": "royal milk tea"
}
```

### PATCH Specific Note
Send a PATCH request to replace the specified fields in the database.

**Note:** Any fields that aren't formatted correctly will be ignored.
If the request has some valid fields & some invalid ones, the valid fields will be replaced.

**Example Request:**
```
curl -X PATCH \
  http://localhost/api/notes/2 \
  -H 'Content-Type: application/json' \
  -d '{
	"body": "Quench AppLe Slam"
}'
```

**Example Response:**
```
HTTP Status Code = 200 OK
Response Body:
{
    "id": 2,
    "body": "Quench AppLe Slam"
}
```

### DELETE Specific Note
Send a DELETE request to... delete the specified note from the database.

**Example Request:**
```
curl -X DELETE \
  http://localhost/api/notes/6
```

**Example Response:**
```
HTTP Status Code = 204 No Content
Response Body:
<Nothing in the body>
```
