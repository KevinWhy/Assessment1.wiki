# Page Contents
* [Application Architecture](#application-architecture)
* [Building & Running the REST API](#building--running-the-rest-api)
    * [Preparing the database for Notes API](#preparing-the-database-for-notes-api)
    * Building the code...
        * [with Eclipse](#building-the-code-with-eclipse)
        * [with Maven](#building-the-code-with-maven)
    * [Running the Notes REST API](#running-the-notes-rest-api)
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

# Application Architecture
This Java application uses Spring Boot & Spring Web to deploy a REST API.
- MySQL is used to store the data.
    - For simplicity, notes are limited to 255 characters in length.
    - However, empty notes **are** allowed in the database.

# Building & Running the REST API
## Preparing the database for Notes API
All of the SQL needed to setup the program is stored in this file: [Example-Notes-Database.sql](https://github.com/KevinWhy/Assessment1/blob/master/Example-Notes-Database.sql)

It creates the SQL user, the notes database, and some example data in the database.

Here's one way to run the file:
1. Download the SQL file above.
2. Log into phpMyAdmin with an admin user.
3. From the home page, click the "Import" tab.
4. Browse for the sql file downloaded in step 1.
5. Finally, click "Go" to run it.

Once the database is setup, continue to the next section.

## Building the code with Eclipse
I wrote the program in Eclipse, so the easiest way to build it is probably via Eclipse:

Instructions assume you have the M2Eclipse add-on.
1. Download the source code.
2. In Eclipse, go to File > Import, and select "Existing Maven Projects".
3. Click "Browse", and navigate to the `KevinY_Notes Rest API` folder.
4. There should be one `pom.xml`. Select it, and click "Finish".
    - The `notes-rest` project should be added to your Workspace.
5. Right click the project, and go to Run As > Maven build...
6. Set the "Goals" to `package`, and click "Run".
    - The jar will be in `KevinY_Notes Rest API/target` folder.

## Building the code with Maven
These instructions are extrapolated from the [Spring website](https://spring.io/guides), but I haven't tested it.

Instructions assume you installed Maven.
1. Download the source code.
2. Open a terminal, and navigate to the `KevinY_Notes Rest API` folder.
3. Execute this command: `mvn package`
    - The jar will be in `KevinY_Notes Rest API/target` folder.

## Running the Notes REST API
Once the jar has been built, you can run it.
1. Ensure the SQL user & database has been set up, and run MySQL.
    - **Note:** The program assumes that MySQL is on port 3306. (This is set in [applications.properties](https://github.com/KevinWhy/Assessment1/blob/master/KevinY_Notes%20Rest%20API/src/main/resources/application.properties))
    - **Warning:** The coding assessment requires the REST API to run on port 80, so ensure that port 80 is free!
    - If you're running MySQL with Apache, you might need to change Apache's server port to something else, like 5000.
2. Open a terminal, and navigate to the `KevinY_Notes Rest API/target` folder.
3. Execute this command: `java -jar notes-rest-0.0.1-SNAPSHOT.jar`
    - If the version changes, replace the `notes-rest-0.0.1-SNAPSHOT.jar` with the actual jar's name.
    - The Notes REST API will be deployed to `http://localhost/api/notes/`

**Alternatively:** If you already imported the project into Eclipse, you don't need to use a terminal.
1. Follow the original instructions' Step 1.
2. Open Eclipse, and open the `notes-rest` project.
3. Run the project's `Main` class as a Java program.

**Note:** Program was tested with Java 11.

# REST API Endpoints

**Note:** When the app is run, the full path to the endpoints will be `http://localhost/api/notes/*`, where `*` is the rest of the URL.
- However, since the server & port may be changed via a config file, the descriptions will omit the first part of the URL: `http://localhost`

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
