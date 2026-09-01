### 1. Understand the existing application;
[Base project](<https://github.com/docker/getting-started-app>)
The project is based on a old docker tutorial to create your first Docker image.

This application is made with web technology.
Its mostly using pure JavaScript, using CommonJS module.
The frontend and the backend aren't separated

Multiple JS libraries are imported as raw file in the codebase ([Babel](<https://babeljs.io/>)/[React](<https://react.dev/>))
The CSS as the same issues `bootstrap.min.css` and `font-awesome/`.

The API as two implementation for two different DB SQLite, MySQL.
It was properly write to prevent hacking (SQL injection).
There also has simple test made, to check if the function of the API work.

There is no deployement setup done (only a base .dockerignore).


### 2. Turn the requirements into a usable backlog;
[Github Project](<https://github.com/orgs/EpitechPGE45-2026/projects/7>)


### 3. Establish your development conventions;
The default Github branch will be dev, every approved, tested changed will be push to main.
Commit will use the git [conventional commits](<https://www.conventionalcommits.org/en/v1.0.0/>) convention.
Branch named beside main, dev will have the format <scope>/<change>.


The project will have a clear CI and quality processes see more in the related [part](<https://github.com/EpitechPGE45-2026/G-ING-900-PAR-9-1-legacy-9/wiki/Sprint-1-%E2%80%93-Foundation-%26-Architecture/_edit#establish-the-ci-and-quality-processes>). 


### 4. Define and implement your target architecture;
The frontend and backend will be separated which will help to have the code more organized, 
- organized
- less interconnect
- 

### 5. Establish a working end-to-end application flow;
All route will be blocked by default if the user isn't authenticated, except auth route.
A docker compose will be set-up as production environment that allow to easily deploy or test locally.



Each part of the app will mainly communicate with websocket see the next [part](>https://github.com/EpitechPGE45-2026/G-ING-900-PAR-9-1-legacy-9/wiki/Sprint-1-%E2%80%93-Foundation-%26-Architecture/_edit#introduce-the-foundations-of-your-event-driven-architecture>) for more information.


### 6. Introduce the foundations of your event-driven architecture;
Naming convention for the event will be PascalCase and past tense.


The backend and the frontend will connect throught websocket, so every information are send as event.
The advantage of event driven is to reduce the call made between the backend and frontend in an environment where update information are needed. No need for the client to ask perpetual the backend if change were made


### 7. Establish the CI and quality processes.
An [eslint](<https://eslint.org/>) configuration as linter and [prettier](<https://prettier.io/>) as a formatter.
We also have a Github Action that run on every change for a pull request to main.
Put dev has the default branch.
Set rules on the branch main to only be able to add change with a pull request from dev.
Create Github Action to deployed (produce the required build artifacts/Docker image) when change made to main.


