# Remember the Bacon Routes

## API Endpoints

#### `users`
+ `GET /api/users/:userId`
+ `POST /api/users` - sign up

#### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

#### `lists`
+ `GET /api/lists` - return all lists of current user
+ `GET /api/lists/:listId` - return the list information
+ `POST /api/list` - create a new list
+ `PATCH /api/list/:listId` - update list name
+ `DELETE /api/list/:listId` - delete the list

#### `tasks`
+ `GET /api/tasks` - return all tasks of current user
+ `GET /api/lists/:listId/tasks` - return all tasks of a list
+ `GET /api/tasks/:taskId` - return the task information
+ `POST /api/tasks` - create a new task
+ `PATCH /api/tasks` - update task name or reassign its listId
+ `DELETE /api/tasks/:taskId` - delete the task

#### `search`
+ `GET /api/search/?taskName=<taskNameToSearch>` - perform search and return matched tasks from all tasks

---

## Frontend Routes
+ `/` - landing page
+ `/login`
+ `/signup`
+ `/search` - search tasks
+ `/lists/:listId/tasks` - current tasks of selected list
+ `/lists/:listId/show` - list summary
+ `/lists` - list index
+ `/list/new` - add a new list
+ `/tasks/:taskId` - show task detail
+ `/tasks/new` - add a new task
<!-- + `/tasks/:taskId/edit` - edit a task -->
