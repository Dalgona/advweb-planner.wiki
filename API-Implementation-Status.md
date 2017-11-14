:tada: :tada: :tada:

- [x] **POST** `/user` &mdash; Create a new user account
- [x] **GET** `/user` &mdash; Get information about the current user
- [x] **PUT** `/user` &mdash; Update user information
- [x] **DELETE** `/user` &mdash; Permanently delete the current user account
- [x] **POST** `/user/authenticate` &mdash; Retrieve a token for an authenticated user

---

- [x] **GET** `/planner` &mdash; Get a list of planners the user owns
- [x] **POST** `/planner` &mdash; Create a new planner
- [x] **GET** `/planner/:id` &mdash; Get information about selected planner
- [x] **PUT** `/planner/:id` &mdash; Modify information or settings of selected planner
- [x] **DELETE** `/planner/:id` &mdash; Permanently delete selected planner and its contents

---

- [x] **GET** `/planner/:id/schedule`
- [x] **GET** `/planner/:id/schedule/:year`
- [x] **GET** `/planner/:id/schedule/:year/:month`
- [x] **GET** `/planner/:id/schedule/:year/:month/:day`

---

- [x] **POST** `/planner/:id/schedule` &mdash; Create a new schedule in selected planner
- [x] **GET** `/schedule/:id` &mdash; Get information of single schedule
- [x] **PUT** `/schedule/:id` &mdash; Modify selected schedule
- [x] **DELETE** `/schedule/:id` &mdash; Permanently delete selected schedule

---

- [x] **GET** `/planner/:id/todo-list` &mdash; Get a list of all to-do lists in specified planner
- [x] **POST** `/planner/:id/todo-list` &mdash; Create a new empty to-do list
- [x] **GET** `/todo-list/:id` &mdash; Get information of single to-do list (with complete list of to-do list items)
- [x] **PUT** `/todo-list/:id` &mdash; Modify information of specified to-do list
- [x] **DELETE** `/todo-list/:id` &mdash; Permanently delete selected to-do list

---

- [x] **POST** `/todo-list/:id/item` &mdash; Append an item to specified to-do list
- [x] **GET** `/todo-item/:id` &mdash; Get information of single to-do list item
- [x] **PUT** `/todo-item/:id` &mdash; Modify information of specified to-do list item
- [x] **DELETE** `/todo-item/:id` &mdash; Permanently delete specified to-do list item

---

- [x] **GET** `/label` &mdash; Get a list of all labels for the current user
- [x] **POST** `/label` &mdash; Create a new label
- [x] **GET** `/label/:id` &mdash; Get information of single label
- [x] **PUT** `/label/:id` &mdash; Modify specified label
- [x] **DELETE** `/label/:id` &mdash; Permanently delete specified label
