Program was built, tested, & ran on Java 11.

**Note:** When I refer to "Terminal", it is the same thing as the "command line".

* [Application Architecture](#application-architecture)
* [Two Sets of Instructions?](#two-sets-of-instructions)
* [Testing the Notes REST API...](#testing-the-notes-rest-api)
    * [with Eclipse](#testing-with-eclipse)
    * [via a Terminal](#alternatively-testing-via-a-terminal)
* [Building the REST API...](#building-the-rest-api)
    * [with Eclipse](#building-the-code-with-eclipse)
    * [via a Terminal](#alternatively-building-the-code-with-a-terminal)
* [Running the Notes REST API...](#running-the-notes-rest-api)
    * [with Eclipse](#running-with-eclipse)
    * [via a Terminal](#alternatively-running-via-a-terminal)

# Application Architecture
This Java application uses Spring Boot & Spring Web to deploy a REST API.
- Dependencies are resolved using Maven.
    - All of the instructions (for Eclipse & a terminal) require some form of Maven to work.
- [H2](http://www.h2database.com/html/main.html) is used to store the data.
    - It's an SQL database engine with slightly different syntax.
- Notes Limitations:
    - For simplicity, notes are limited to 255 characters in length.
    - Also, null notes are **not** allowed in the database.
    - However, empty notes **are** allowed in the database.

# Two Sets of Instructions?
I wrote the program in Eclipse, so the easiest way to test it is probably via Eclipse. However, since many people don't use Eclipse, I included a set of instructions that *should* work from any terminal.

# Testing the Notes REST API
## Testing with Eclipse
Instructions assume you have the M2Eclipse add-on. It might require some JUnit add-on as well.
1. Download the source code.
2. In Eclipse, go to File > Import, and select "Existing Maven Projects".
3. Click "Browse", and navigate to the `KevinY_Notes Rest API` folder.
4. There should be one `pom.xml`. Select it, and click "Finish".
    - The `notes-rest` project should be added to your Workspace.
5. Right click the project, and go to Run As > Maven test
    - The test output will be displayed in the Console window.
    - Also, you can see more detailed info via the JUnit window.
        - You may have to open it manually via: Window > Show View > Other...

## Alternatively, Testing via a Terminal
These instructions are extrapolated from the [Spring website](https://spring.io/guides), but I haven't tested it.

Instructions assume you installed Maven.
1. Download the source code.
2. Open a terminal, and navigate to the `KevinY_Notes Rest API` folder.
3. Execute this command: `mvn test`
    - The test output will be displayed in the terminal.

# Building the REST API
The final program reads & saves data to a file, making the program a bit more troublesome to build.

However, the steps to test & build are very similar.

## Building the code with Eclipse
If you already imported the project into Eclipse, you don't need to use a terminal.
1. Open the `notes-rest` project in Eclipse by following Steps 1-4 of [Testing with Eclipse](#testing-with-eclipse).
    - **Note:** If the project is already open in Eclipse, you don't need to redo this step.
2. Right click the project, and go to Run As > Maven build...
3. Set the "Goals" to `package`, and click "Run".
    - The jar will be in `KevinY_Notes Rest API/target` folder.

## Alternatively, Building the code with a Terminal
These instructions are also extrapolated from the [Spring website](https://spring.io/guides). I haven't tested this either.

Instructions assume you installed Maven.
1. Download the source code.
2. Open a terminal, and navigate to the `KevinY_Notes Rest API` folder.
3. Execute this command: `mvn package`
    - The jar will be in `KevinY_Notes Rest API/target` folder.


# Running the Notes REST API
## Running with Eclipse
**Note:** If you're using Eclipse, you do **not** need to build the project to run it.

1. Open Eclipse, and open the `notes-rest` project.
    - Again, this is Steps 1-4 of [Testing with Eclipse](#testing-with-eclipse).
2. Download the sample database: [notesDB.mv.db](https://github.com/KevinWhy/Assessment1/blob/master/notesDB.mv.db)
    - Move that file into the program's main folder (aka: the `KevinY_Notes Rest API` folder)
    - **Note:** If the database isn't moved into the program's folder, the program will create a very similar looking file... and still cause errors.
        - This is because program was configured for deployment, where the database format shouldn't be changed randomly.
        - **Note:** Configuration is defined by: [application.properties](https://github.com/KevinWhy/Assessment1/blob/master/KevinY_Notes%20Rest%20API/src/main/resources/application.properties)... specifically: `spring.jpa.hibernate.ddl-auto`
3. Run the project's `Main` class as a Java program.

## Alternatively, running via a Terminal
If you're using a terminal, you **will** have to build the project to run it.

Once you're done building the jar:
1. Download the database file listed in the Eclipse run instructions: Step 2.
    - However, you **must** place the database file in the jar's folder instead (aka: the `KevinY_Notes Rest API/target` folder)
2. Open a terminal, and navigate to the `KevinY_Notes Rest API/target` folder.
3. Execute this command: `java -jar notes-rest-0.0.1-SNAPSHOT.jar`
    - If the version changes, replace the `notes-rest-0.0.1-SNAPSHOT.jar` with the actual jar's name.
    - The Notes REST API will be deployed to `http://localhost/api/notes/`

---

Now that the program is running, you may be interested in: The [Note Rest API endpoints](https://github.com/KevinWhy/Assessment1/wiki/REST-API-Endpoints)
