* [Application Architecture](#application-architecture)
* [Building & Running the REST API](#building--running-the-rest-api)
    * Building the code...
        * [with Eclipse](#building-the-code-with-eclipse)
        * [with Maven](#building-the-code-with-maven)
    * [Running the Notes REST API](#running-the-notes-rest-api)

# Application Architecture
This Java application uses Spring Boot & Spring Web to deploy a REST API.
- [H2](http://www.h2database.com/html/main.html) is used to store the data.
        - It's an SQL database engine with slightly different syntax.
    - For simplicity, notes are limited to 255 characters in length.
    - However, empty notes **are** allowed in the database.

# Building & Running the REST API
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
1. Download the sample database: [notesDB.mv.db](https://github.com/KevinWhy/Assessment1/blob/master/notesDB.mv.db)
    - Move that file into the folder with the jar (aka: the `KevinY_Notes Rest API/target` folder)
    - **Note:** If the database isn't moved into the jar's folder, the program will create a very similar looking file... and still cause errors.
        - This is because program was configured for deployment, where the database format shouldn't be changed randomly.
        - **Note:** Configuration is defined by: [application.properties](https://github.com/KevinWhy/Assessment1/blob/master/KevinY_Notes%20Rest%20API/src/main/resources/application.properties)... specifically: `spring.jpa.hibernate.ddl-auto`
2. Open a terminal, and navigate to the `KevinY_Notes Rest API/target` folder.
3. Execute this command: `java -jar notes-rest-0.0.1-SNAPSHOT.jar`
    - If the version changes, replace the `notes-rest-0.0.1-SNAPSHOT.jar` with the actual jar's name.
    - The Notes REST API will be deployed to `http://localhost/api/notes/`

**Alternatively:** If you already imported the project into Eclipse, you don't need to use a terminal.
1. Follow the original run instructions' Step 1.
    - However, the database file must be placed in the `KevinY_Notes Rest API` folder instead.
2. Open Eclipse, and open the `notes-rest` project.
3. Run the project's `Main` class as a Java program.

**Note:** Program was tested with Java 11.

---

Now that the program is running, you may be interested in: The [Note Rest API endpoints](https://github.com/KevinWhy/Assessment1/wiki/REST-API-Endpoints)
