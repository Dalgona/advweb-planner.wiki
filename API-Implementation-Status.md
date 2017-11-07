- [x] **POST** `/user` &mdash; Create a new user account
- [ ] **GET** `/user` &mdash; Get information about the current user
- [ ] **PUT** `/user` &mdash; Update user information
- [ ] **DELETE** `/user` &mdash; Permanently delete the current user account
- [x] **POST** `/user/authenticate` &mdash; Retrieve a token for an authenticated user

---

- [ ] **GET** `/planner` &mdash; Get a list of planners the user owns
- [ ] **POST** `/planner` &mdash; Create a new planner
- [ ] **GET** `/planner/:id` &mdash; Get information about selected planner
- [ ] **PUT** `/planner/:id` &mdash; Modify information or settings of selected planner
- [ ] **DELETE** `/planner/:id` &mdash; Permanently delete selected planner and its contents

---

- [ ] **GET** `/planner/:id/schedules`
- [ ] **GET** `/planner/:id/schedules/:year`
- [ ] **GET** `/planner/:id/schedules/:year/:month`
- [ ] **GET** `/planner/:id/schedules/:year/:month/:day`

---

- [ ] **POST** `/planner/:id/schedule` &mdash; Create a new schedule in selected planner
- [ ] **GET** `/schedule/:id` &mdash; Get information of single schedule
- [ ] **PUT** `/schedule/:id` &mdash; Modify selected schedule
- [ ] **DELETE** `/schedule/:id` &mdash; Permanently delete selected schedule

---

- [ ] **GET** `/planner/:id/todo-lists` &mdash; Get a list of all to-do lists in specified planner
- [ ] **POST** `/planner/:id/todo-list` &mdash; Create a new empty to-do list
- [ ] **GET** `/todo-list/:id` &mdash; Get information of single to-do list (with complete list of to-do list items)
- [ ] **PUT** `/todo-list/:id` &mdash; Modify information of specified to-do list
- [ ] **DELETE** `/todo-list/:id` &mdash; Permanently delete selected to-do list

---

- [ ] **POST** `/todo-list/:id/item` &mdash; Append an item to specified to-do list
- [ ] **GET** `/todo-item/:id` &mdash; Get information of single to-do list item
- [ ] **PUT** `/todo-item/:id` &mdash; Modify information of specified to-do list item
- [ ] **DELETE** `/todo-item/:id` &mdash; Permanently delete specified to-do list item

---

- [ ] **GET** `/labels` &mdash; Get a list of all labels for the current user
- [ ] **POST** `/label` &mdash; Create a new label
- [ ] **GET** `/label/:id` &mdash; Get information of single label
- [ ] **PUT** `/label/:id` &mdash; Modify specified label
- [ ] **DELETE** `/label/:id` &mdash; Permanently delete specified label
