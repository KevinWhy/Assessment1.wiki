Program was built & tested in Firefox & Google Chrome.

**Note:** When I refer to the "Terminal", it is the same thing as the "command line".

- [Application Architecture](#application-architecture)
    - [Request Limits](#request-limits)
- [Preparing the Project](#preparing-the-project)
- [Testing the GUI](#testing-the-gui)
    - [Using Cached Issues](#using-cached-issues)
- [Building & Running the Compiled GUI](#building--running-the-compiled-gui)

# Application Architecture
The application was built using Angular and these libraries:
- [Octokit/rest](https://github.com/octokit/rest.js/)
    - A library built to consume Github's Issue API
    - **Note:** I also used some deprecated code to parse the "Link" header of the issue responses
        - https://github.com/gr2m/octokit-pagination-methods/blob/master/lib/get-page-links.js
- [ngx-markdown](https://github.com/jfcere/ngx-markdown)
    - A library to parse Markdown, used to display the issues' contents
- [ng-bootstrap](https://ng-bootstrap.github.io)
    - A library for quickly building themed components
    - Is based on the [Bootstrap library](https://getbootstrap.com/)
- [Font Awesome](https://fontawesome.com/)
    - A large collection of neat icons

The GUI is built to handle any amount of issues in a repository, which means it needs to pay close attention to [Github's Request Limits](https://developer.github.com/v3/#rate-limiting).

## Request Limits
The Github Issue API limits how many requests can be sent in a certain time frame. This means that the GUI might not be able to ask for all the issues at once. To avoid this issue, the GUI only requests up to 30 issues at a time.

- To avoid suddenly throwing errors at the user, the GUI displays how many requests you can still make before the limit is exceeded.
- However, if the user does pass the limit, the GUI won't display any issues at all.
    - To test the GUI during this time-frame, I've written some code to serve issues that I saved beforehand. For more info, refer to: [Testing the GUI](#testing-the-gui)

# Preparing the Project
The GUI was built with the Angular CLI. To build & run the app, you'll need the Angular CLI. Instructions to install it can be found at: [Angular's Getting Started Guide](https://angular.io/guide/quickstart)

Once you installed Angular CLI, you'll need to download the dependencies for the project.
1. Download the source code.
2. Open a terminal, and navigate to the `AngularIssues` folder.
3. Run this command: `npm install`
    - This will run for a while, and install all the dependencies.

# Testing the GUI
I haven't written any end-to-end tests, but you can test the project by running the GUI manually.
1. If you haven't already, follow the instructions in the section: [Preparing the Project](#preparing-the-project)
2. Open a terminal, and navigate to the `AngularIssues` folder.
3. Run this command: `ng serve`
    - This should deploy the GUI on `localhost:4200`
4. Open a web browser, and go to the page the Angular deployed.
    - **Note:** The Terminal should say something like: `Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/`
    - That is the webpage you need to access.

## Using Cached Issues
To test the GUI without hitting the rate limit, I wrote some code to serve issues that I saved beforehand. The file is located at: [savedIssuesResponse.json](https://github.com/KevinWhy/Assessment1/blob/master/AngularIssues/src/assets/savedIssuesResponse.json)

**Note:** The GUI adds the current page number to first cached issue's title.

To use those issues, follow these steps:
1. Open the `environment.ts`, which is in the `AngularIssues\src\environments` folder.
2. Set `useCachedResponses` to `true`, and save the file.
3. If Angular already deployed the GUI, you might have to restart it.
    - Otherwise, follow the instructions in the section: [Testing the GUI](#testing-the-gui)

# Building & Running the Compiled GUI
Angular CLI also lets you build the project into HTML, Javascript, & CSS.
1. If you haven't already, follow the instructions in the section: [Preparing the Project](#preparing-the-project)
2. Open a terminal, and navigate to the `AngularIssues` folder.
3. Run this command: `ng build --prod`
    - **Note:** If you don't add the `--prod` parameter, the final page will have a big, red debug button.
        - Building with a production environment removes the debug button.
    - Once the command is finished, the GUI will be built in the `AngularIssues\dist\AngularIssues` folder.
4. Navigate to the folder that the GUI was built in, and open `index.html` with a web browser.
