## Frontend Routes
### `/login`
#### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`

### `/signup`
#### Sign up page
This page displays a sign in form
* `GET /signup`
* `POST /signup`

### `/`
#### Landing page
This page displays a _'cute stuff'_ with buttons for signup and logging in
* `GET /`

### `/list/:id`
#### List page
This page displays a list with all its tasks
* `GET /list/:id`

### `/list`
#### List creation form
This page displays a form for list creation
* `POST /list`

### `/list/:id/tasks`
#### Task creation/edit/delete Page
This page allows for the creation of tasks, as well as editing and deleting tasks
* `POST /list/:id/tasks`
* `PATCH /list/:id/tasks/:id`
* `DELETE /list/:id/tasks/:id`

### `/tasks`
#### List all tasks at once
This page displays all of a users tasks at once
* `GET /tasks`

### `/profile`
#### Be able to edit profile
This page allows the user to edit their profile
* `POST /profile`

### `/demoUser`
#### Allow someone to navigate through the page without signing in/ erase all information when logged out
This page allows the user to create a demo profile
* `GET /demoUser(/lists,/tasks)`

Backend Routes
### `/searchResults`
#### Be able to search
This page shows the results for the search bar submission
* `GET /search results {query="whatever you searched"} ex.(search?q=anything)