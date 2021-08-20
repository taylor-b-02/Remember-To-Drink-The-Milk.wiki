# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tasks
* A logged in user can check/uncheck tasks dynamically `PATCH /tasks/:id`

### `/login`
#### Log in page
This page displays a log in form
* `POST /login`

### `/signup`
#### Sign up page
This page displays a sign in form
* `POST /signup`

### `/lists/create`
#### List creation form
This page displays a form for list creation
* `POST /list`

### `/list/:id/tasks`
#### Task creation/edit/delete Page
This page allows for the creation of tasks, as well as editing and deleting tasks
* `POST /list/:id/tasks`
* `PATCH /list/:id/tasks/:id`
* `DELETE /list/:id/tasks/:id`

### `/profile`
#### Be able to edit profile
This page allows the user to edit their profile
* `POST /profile`
