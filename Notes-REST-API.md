# Page Contents
* [Running the REST API](#running-the-rest-api)
* [REST API Endpoints](#rest-api-endpoints)
    * [Notes Collection Endpoint](#notes-collection-endpoint)
        * [GET List of Notes](#get-list-of-notes)
        * [POST a New Note](#post-a-new-note)
    * [Specific Note Endpoint](#specific-noteendpoint)
        * [GET Specific Note](#get-specific-note)
        * [PUT Specific Note](#put-specific-note)
        * [PATCH Specific Note](#patch-specific-note)
        * [DELETE Specific Note](#delete-specific-note)

# Running the REST API
Run MySQL, add the user, build the jar, & run the jar. <TODO: Actual instructions>

# REST API Endpoints

## Notes Collection Endpoint
This endpoint, located at `/api/notes/`, runs operations on multiple notes.

It's also used to create new notes.

### GET List of Notes
Send a GET request to receive an array of all the notes in the database.

**Example Request:**
```
hi
```

**Example Response:**
```
words
```

**Filtering List with Queries**
You can also request only notes that contain a specific string via a query parameter:
"query"

**Example Request:**
```
hi
```

**Example Response:**
```
words
```

- Notice: The query is case-insensitive, so notes containing "apple" and "aPPle" are also returned.

### POST a New Note
Send a POST request with the new note as the body to store that note in the database.

**Example Request:**
```
```

**Example Response:**
```
```

## Specific Note Endpoint:
This endpoint, located at `/api/notes/{id}/`, runs operations on
the note with the specified id.

### GET Specific Note
Send a GET request to get all the information on the note specified.

**Example Request:**
```
```

**Example Response:**
```
```

### PUT Specific Note
Send a PUT request to replace the specified note in the database.
Note: If the request isn't formatted correctly, the note will NOT be changed.

**Example Request:**
```
```

**Example Response:**
```
```

### PATCH Specific Note
Send a PATCH request to replace the specified fields in the database.
Note: Any fields that aren't formatted correctly will be ignored.
If the request has some valid fields & some invalid ones, the valid fields will be replaced.

**Example Request:**
```
```

**Example Response:**
```
```

### DELETE Specific Note
Send a DELETE request to... delete the specified note from the database.

**Example Request:**
```
```

**Example Response:**
```
```
