# Establish a Working End to End Application Flow

## Secure Routes

All routes are blocked by default when the user is not authenticated, except the auth routes.

## Production Environment

A Docker Compose stack is set up as the production environment, so the application can be deployed or tested locally with a single command.

## Error Handling

Every backend/database error is handled by the frontend, so the whole application is not blocked when a single request returns a 500.

## Complete Data Models

The user and task data models are complete but simple, so specific users or objects are easy to identify when tracking errors or bugs.
