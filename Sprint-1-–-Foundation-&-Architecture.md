### 1. Understand the existing application;
See the full [[Code Review]] of the existing application.


### 2. Turn the requirements into a usable backlog;
The backlog is tracked on the [GitHub Project board](<https://github.com/orgs/EpitechPGE45-2026/projects/7>).


### 3. Establish your development conventions;
The default Github branch will be dev, every approved, tested changed will be push to main.
Commit will use the git [conventional commits](<https://www.conventionalcommits.org/en/v1.0.0/>) convention.
Branch named beside main, dev will have the format <scope>/<change>.


### 4. Define and implement your target architecture;
The frontend and backend will be separated which will help to have the code more organized, and allow the application to scale far more easier?
Communication will be with a REST API and web-socket for event management.
Dependencies will be handle by npm.
We keep the two database but used with interface.


### 5. Establish a working end-to-end application flow;
All route will be blocked by default if the user isn't authenticated, except auth route.
A docker compose will be set-up as production environment that allow to easily deploy or test locally.
Every backend/database error would be correctly handled by the frontend so that the whole application is not blocked when a single request returns a 500 error 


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
