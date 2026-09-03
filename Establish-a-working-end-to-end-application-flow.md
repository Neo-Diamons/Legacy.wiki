## Secure Routes
All route will be blocked by default if the user isn't authenticated, except auth route.

## Production environnment
A docker compose will be set-up as production environment that allow to easily deploy or test locally.

## Error Handling
Every backend/database error would be correctly handled by the frontend so that the whole application is not blocked when a single request returns a 500 error

## Complete Data Models
The data models for users and tasks will be complete and simple so it is easy to identify specific users or objects to track errors or bugs.
