
## API Endpoints

#### `users`
+ `GET /api/users/:user_id`
+ `POST /api/users` - sign up

#### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

#### `lists`
+ `GET /api/lists` - return all lists of current user
+ `GET /api/lists/:list_id` - show list
+ `POST /api/list` - create a new list
+ `PATCH /api/list/:list_id` - update list name
+ `DELETE /api/list/:list_id` - delete list

#### `tasks`
+ `GET /api/tasks` - return all tasks of current user
+ `GET /api/lists/:list_id/tasks` - return all tasks of a list
+ `GET /api/tasks/:task_id` - return the task information
+ `POST /api/tasks` - create a new task
+ `PATCH /api/tasks` - update task name or reassign its listId
+ `DELETE /api/tasks/:task_id` - delete the task

#### `search tasks`
+ `GET /api/search/?task_name=<task_name_to_search>` - perform search and return matched tasks from all tasks

---

## Frontend Routes
+ `/` - landing page
+ `/login`
+ `/signup`
+ `/lists/:listId` - list show

<!-- + `/search` - search tasks -->
<!-- + `/list/new` - add a new list -->
<!-- + `/lists/:listId/show` - list summary -->
<!-- + `/tasks/:taskId` - show task detail
+ `/lists/:listId/tasks` - current tasks of selected list -->
<!-- + `/tasks/new` - add a new task -->
<!-- + `/tasks/:taskId/edit` - edit a task -->
