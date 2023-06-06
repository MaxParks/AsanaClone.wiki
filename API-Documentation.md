# Asana Clone



##  User Authentication and Authorization
### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: Endpoints that require authentication

 *  Error Response: Require authentication

    * Status Code: 401
    * Headers:
      * Content-Type: application/json
    * Body:

    ```json
    {
    "message": "Authentication required",
    "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

* Request: Endpoints that require proper authorization

* Error Response: Require proper authorization

  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "message": "Forbidden",
    "statusCode": 403
    }
    ```

##  User Endpoints
###  Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

* Require Authentication: No
* Require Authorization: No

* Request

  * Method: POST
  * URL: /api/auth/signup
  * Headers:
     * Content-Type: application/json
  * Body:

    ```json
    {
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@gmail.com",
    "password": "secret password"
    }
    ```
* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "id": 1,
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@gmail.com",
  "owned_projects": [],
  "owned_tasks": [],
  "owned_teams": [],
  "user_teams": [],
  "assigned_tasks": [],
  "comments": [],
  "created_at": "06/05/2023",
}
```

* Error Response: User already exists with the specified email

  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "message": "User already exists",
    "statusCode": 403,
    "errors": {
        "email": "User with that email already exists"
    }
    }
    ```

* Error Response: Body validation errors

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": {
        "firstName": "First Name is required",
        "lastName": "Last Name is required",
        "email": "Invalid email address"
    }
    }
    ```

###  Log In a User

Authenticate and log in a user.

* Require Authentication: No
* Require Authorization: No

* Request

  * Method: POST
  * URL: /api/login
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
    "email": "john.smith@gmail.com",
    "password": "secret password"
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "assigned_tasks": [
        1
    ],
    "comments": [
        2
    ],
    "created_at": "05/31/2023",
    "email": "marnie@aa.io",
    "firstName": "Marnie",
    "id": 2,
    "lastName": "Johnson",
    "owned_projects": [
        2
    ],
    "owned_tasks": [
        2
    ],
    "owned_teams": [
        2
    ],
    "user_teams": []
    }
    ```

* Error Response: Invalid credentials

  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": [
        "password : Invalid credentials."
    ]
    }
    ```

* Error response: Body validation errors

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": [
        "email : Email is required.",
        "password : Password is required."
    ]
    }
    ```

### Retrieve User Dashboard

Retrieve the user's relevant tasks and projects to display on dashboard.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: GET
  * URL: /api/user/dashboard


* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
        "assigned_tasks": {
            "1": {
                "assigned_to": 2,
                "comments": [
                    1,
                    2
                ],
                "completed": false,
                "created_at": "05/31/2023",
                "description": "This is task 1",
                "due_date": "05/31/2023",
                "id": 1,
                "name": "Task 1",
                "owner_id": 1,
                "project_id": 1,
                "updated_at": "05/31/2023"
            }
        },
        "email": "marnie@aa.io",
        "firstName": "Marnie",
        "id": 2,
        "lastName": "Johnson",
        "projects": {
            "1": {
                "created_at": "05/31/2023",
                "description": "This is a project from Marnie",
                "due_date": "Fri, 15 Dec 2023 00:00:00 GMT",
                "id": 2,
                "name": "Not Project 2",
                "owner_id": 2,
                "tasks": [],
                "team_id": 1,
                "updated_at": "06/03/2023"
            }
        },
        "teams": {}
     }
     ```

# Project Endpoints
### Retrieve Project by ID

Retrieve a specific project by its ID.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: GET
  * URL: /api/projects/:id

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "created_at": "05/31/2023",
    "description": "This is a project from demo",
    "due_date": "Sun, 31 Dec 2023 00:00:00 GMT",
    "id": 1,
    "name": "Demo Project",
    "owner_id": 1,
    "tasks": [
      {
        "assigned_to": 2,
        "completed": false,
        "description": "This is task 1",
        "due_date": "2023-05-31",
        "id": 1,
        "name": "Task 1"
      }
    ],
    "team_id": 1,
    "team_members": {
        "1": {
            "email": "demo@aa.io",
            "firstName": "Demo",
            "lastName": "User"
        },
        "2": {
            "email": "marnie@aa.io",
            "firstName": "Marnie",
            "lastName": "User"
        },
        "3": {
            "email": "alice@aa.io",
            "firstName": "Alice",
            "lastName": "User"
        }
    }
    "updated_at": "05/31/2023"
    }
    ```

* Error Response: Project not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Project not found",
    "statusCode": 404
    }
    ```

### Create New Project

Create a new project.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: POST
  * URL: /api/projects
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "owner_id": 1,
    "team_id": 1,
    "name": "Project A",
    "description": "a cool project",
    "due_date": "07/01/2023",
    }
    ```
* Successful Response:

  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "id": 1,
    "owner_id": 1,
    "team_id": 1,
    "name": "Project A",
    "description": "a cool project",
    "due_date": "07/01/2023",
    "tasks": [],
    "created_at": "06/06/2023"
    "updated_at": "06/06/2023"

    }
    ```
* Error Response: Invalid date

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": [
         "team_id: Team is required.",
         "name: Name is required.",
         "due_date: Invalid due_date format. It should be in MM/DD/YYYY format",
         "description: Description is required."
    ]
    }
    ```
### Update Project

Update a specific project by its ID.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: PUT
  * URL: /api/projects/:id
  * Headers:
      * Content-Type: application/json
  * Body:

    ```json
    {
       "team_id": "1"
       "name": "New Project Name",
       "description": "a cool project",
       "due_date": "07/01/2023",
    }
    ```
* Successful Response:

  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
       "id": 1,
       "owner_id": 1,
       "team_id": 1,
       "name": "New Project Name",
       "description": "a cool project",
       "due_date": "07/01/2023",
       "tasks": [
          2
       ]
       "created_at": "06/06/2023"
       "updated_at": "06/09/2023"
    }
    ```
* Error Response: Project not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "message": "Project not found",
    "statusCode": 404
    }
    ```

### Delete Project

Delete a specific project by its ID.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: DELETE
  * URL: /api/projects/:id

* Successful Response:

  * Status Code: 204
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Successfully Deleted."
    }
    ```

* Error Response: Project not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Project not found",
    "statusCode": 404
    }
    ```

## Task Endpoints
### Retrieve a specific task by ID

Retrieves a specific task by its ID.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: GET
  * URL: /api/tasks/:id

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    [
    {
        "id": 1,
        "name": "Task 1",
        "description": "Description of Task 1",
        "assigned_to": 2,
        "due_date": "2023-05-20",
        "completed": false,
        "project_id": 1,
        "created_at": "2023-05-18T10:30:00Z"
        "updated_at": "2023-05-18T10:30:00Z",
        "comments":
            [
            {
            "id": 1,
            "user_id": 1,
            "task_id": 1,
            "comment": "First comment :D"
            },
            {
            "id": 2,
            "user_id": 1,
            "task_id": 1,
            "comment": "Second comment :)))"
            }
        ]
    }
    ]
    ```

* Error Response: Task not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "message": "Task not found",
  "statusCode": 404
}
```

### Retrieve Tasks assigned to the Current User

Retrieve tasks assigned to the current User.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: GET
  * URL: /api/tasks/current

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    "Tasks": {
      "1": {
        "name": "Task 1",
        "description": "This is task 1",
        "due_date": "5/31/2023",
        "completed": "False",
        "owner": {
           "firstName": "Joe",
        },
        "assignee": "John",
        "project": {
          "name": "Project 1"
        },
        "comments": { 
         "1": {
           "comment": "Good work!",
           "created_at": "5/20/2023",
           "user": {
             "firstName": "Sydney"
          },
        } 
      }
    }
    ```

### Create a new task

Creates a new task.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: POST
  * URL: /api/tasks
  * Body:
  ```json
  {
    "name": "New Task",
    "description": "Description of the New Task",
    "assigned_to": 3,
    "due_date": "2023-05-25",
    "completed": false,
    "project_id": 1
  }
  ```

 * Successful Response:

    * Status Code: 201
    * Headers:
      * Content-Type: application/json
    * Response Body:
    ```json
    {
    "id": 3,
    "name": "New Task",
    "description": "Description of the New Task",
    "assigned_to": 3,
    "comments": [],
    "due_date": "2023-05-25",
    "completed": false,
    "project_id": 1,
    "created_at": "2023-05-18T14:15:00Z"
    "updated_at": "2023-05-18T10:30:00Z"
    }
    ```

  * Error Response: Invalid request body

    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Response Body:
    ```json
    {
    "errors": [
        "name : Name is required.",
        "description : Description is required.",
        "assigned_to : Assignee is required.",
        "due_date : Invalid due_date format. It should be in MM/DD/YYYY format",
        "project_id : Project is required."
    ]
    }
    ```


### Update a specific task by ID

Updates a specific task by its ID.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: PUT
  * URL: /api/tasks/:id
  * Body:
  ```json
    {
    "name": "Updated Task",
    "description": "Updated description",
    "assigned_to": 2,
    "due_date": "2023-05-23",
    "completed": true,
    "project_id": 1
  }
  ```

  * Successful Response:

    * Status Code: 200
    * Headers:
      * Content-Type: application/json
    * Response Body:
    ```json
    {
      "id": 1,
      "name": "Updated Task",
      "description": "Updated description",
      "assigned_to": 2,
      "due_date": "2023-05-23",
      "completed": true,
      "project_id": 1,
      "created_at": "2023-05-18T10:30:00Z"
      "updated_at": "2023-05-18T10:30:00Z"
  }
  ```

  * Error Response: Task not found

    * Status Code: 404
    * Headers:
      * Content-Type: application/json
    * Response Body:

   ```json
   {
     "message": "Task not found",
     "statusCode": 404
    }
   ```

### Delete Task

Delete a specific task by its ID.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: DELETE
  * URL: /api/tasks/:id


* Successful Response:

  * Status Code: 204
  * No response body is returned.

* Error Response: Task not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:

   ```json
   {
     "message": "Task not found",
     "statusCode": 404
   }
   ```

### Create a new comment on task

Creates a new comment on a specific task.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: POST
  * URL: /api/tasks/:id
  * Body:

  ```json
  {
    "comment": "This is a new comment"
  }
  ```

  * Successful Response:

    * Status Code: 201
    * Headers:
      * Content-Type: application/json
    * Response Body:
    ```json
    {
     "id": 1,
     "user_id": 1,
     "task_id": 1,
     "comment": "This is a new comment"
     "created_at": "2023-05-18T10:30:00Z"
     "updated_at": "2023-05-18T10:30:00Z"
    }
    ```

  * Error Response: Invalid request body

    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Response Body:
   ```json
   {
     "message": "Invalid request body",
     "statusCode": 400
   }
   ```

### Delete a comment on a Task

Delete a comment from a specific task.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: DELETE
  * URL: /api/tasks/:id/:commentId


* Successful Response:

  * Status Code: 204
  * No response body is returned.

* Error Response: Comment not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:

   ```json
   {
     "message": "Comment not found",
     "statusCode": 404
   }
   ```

## Team Endpoints
### Retrieve a specific team by ID

Retrieves a specific team by it's ID.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: GET
  * URL: /api/teams/:id

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

   ```json
     {
     "id": 1,
     "name": "Team A",
     "owner_id": 1,
     "description": "A cool team",
     "created_at": "2023-05-17T12:00:00Z"
     "updated_at": "2023-05-18T10:30:00Z"
   }
   ```

* Error Response: Team not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "message": "Team not found",
  "statusCode": 404
}
```


### Create a Team

Creates a new team.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: POST
  * URL: /api/teams
  * Body:
  ```json
  {
    "name": "New Team"
  }
  ```

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

  ```json
  {
    "id": 3,
    "name": "New Team",
    "owner_id": 1,
    "created_at": "2023-05-18T14:15:00Z",
    "updated_at": "2023-05-18T14:15:00Z"
  }
  ```

* Error Response: Invalid request body

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Invalid request body",
    "statusCode": 400
    }
    ```

### Update a specific team by ID

Adds a new member to a team

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: PUT
  * URL: /api/teams/:teamId/members
  * Body:

    ```json
        {
        "user_id": 1
    }
    ```

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
        "message": "Team member successfully added!"
    }
    ```

  * Error Response: Team not found

    * Status Code: 404
    * Headers:
      * Content-Type: application/json
    * Response Body:
    ```json
    {
    "message": "Team not found",
    "statusCode": 404
    }
    ```
### Delete Team

Delete a specific team by its ID.

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: DELETE
  * URL: /api/tasks/:id

* Successful Response:

  * Status Code: 204
  * No response body is returned.

* Error Response: Team not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Team not found",
    "statusCode": 404
    }
    ```