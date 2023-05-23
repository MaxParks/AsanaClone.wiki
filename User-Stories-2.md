# User Authentication:

## SIGN UP:
 As a new user, I want to be able to sign up for an account so that I can access the project management features.

Acceptance Criteria:
* When logged out, I should see a "Sign up" button next to the "Log in" button		
* Upon clicking the Sign Up button a modal should appear
* The modal should include a form listing Email address and Password
* The "Sign up" button should be disabled when any field is empty.
* Upon closing and reopening sign-up modal, all fields are empty (all data entered before has been cleared).
* I should be able to see a button for sign up
* Upon successful sign-up, I should be logged in and redirected to the dashboard or home page.

## LOGIN:
As a registered user, I want to be able to log in to my account securely to access my projects and tasks.

Acceptance Criteria:
* Upon clicking the "Log in" button or menu option, it opens a modal pop-up that prompts the Username and Password input boxes and a "Log in" button.
* I should be able to enter my email and password to log in.
* In the log-in modal, an extra link or button is available with the label "Demo User". Upon clicking this "Demo User" button, it will log the user into the "demo" account.
* After successful login, I should be redirected to the dashboard or home page.

## LOGOUT:
As a logged-in user, I want the ability to log out of my account to ensure the security of my information.

Acceptance Criteria:
* I should be able to click on a "Logout" button or link.
* After logging out, I should be redirected to the login page or a logged-out state.

# Project Management:

## CREATE PROJECT:
As a user, I want to create a new project so that I can organize my tasks and collaborate with team members.

Acceptance Criteria:
* there should be a create a project button that once clicked redirects the user to the create project page.
* I should see a form and be able to provide a project name, select a team, description, and set a due date.
* there should be a button on the form to create the project
* the button should be disabled if the entries are not filled
* After creation, the project should be visible in the project list.

## READ PROJECT:
As a user, I want to be able to view all my projects and their associated tasks.

Acceptance Criteria:
* I should be able to click a project on my dashboard or home page.
* Clicking on a project should display the project details and its tasks.
* I should be able to see my project description, due date, tasks, to do list, and completed list.

## UPDATE PROJECT:
As a user, I want the ability to update project details, such as the project name, description, and due date.

Acceptance Criteria:
* I should be able to click a drop down or button to enter the edit mode for a project.
* A modal should appear with a form to edit my Project name, description, due date, and team.
* I should see a Save button at the bottom of the form that once clicked redirects the user back to the project page.
* On successful update the user should see the updated information on the project.
* the save button is disabled if nothing has been changed and clicking anywhere else but the modal will close the update/edit modal resetting not saved information if opened again.

## DELETE PROJECT:
As a user, I want to be able to delete a project that is no longer needed.

Acceptance Criteria:
* there should be a drop down on the project page with a delete project button.
* once the delete project button is clicked the user should see a modal pop up stating ae you sure you want to delete project name along with any tasks associated with it.
* The delete modal should include a cancel and delete button
* Once the delete button is clicked the user is redirected to the dashboard or home page and that project and its tasks are no longer available and are deleted.

# Task Management:

## CREATE TASK:
As a user, I want to create a new task within a project.

Acceptance Criteria:
* On the project screen there should be a button to Add Task
* Once the add task button is clicked a modal should appear.
* The modal should have a form including task name, assigned user, project, due date, and description
* There should be a button on the modal to create task that is disabled when the form is missing input.
* After creation, the task should be visible in the project's task list.

## READ TASK:
As a user, I want to view all my tasks including their title and the due date.

Acceptance Criteria:
* The user should be able to click the my tasks button on the navbar and be redirected to the tasks page.
* The tasks page should show task name, to do list, completed list, due date and an add task button for all tasks.

## UPDATE TASK:
As a user, I want the ability to update task details, such as the task name, description, due date and completion status.

Acceptance Criteria:
* The user should be able to click on a task and see a pop up for edit task details.
* Once the edit task details button has been clicked a modal with a form will appear.
* The edit task detials form will include task name, assigned member, due date, description, and a button for saving the update.
* The save button will be disabled if nothing has been changed.
* Once the user clicks the save button the modal will close and the newly updated information will be shown.

## DELETE TASK:
As a user, I want to be able to delete a task that is no longer relevant or needed.

Acceptance Criteria:
* The user should see a drop down including edit task details and delete task.
* If the user clicks delete task a modal will appear asking the user if they are sure they want to delete the task with a delete and a cancel button.
* If the user clicks the delete button the task will be deleted and the user will be redirected to the tasks page.

# Team Management:

## CREATE TEAM:
As a user, I want to create a new team to collaborate with specific members.

Acceptance Criteria:
* The user should see a Teams list on their navbar that has an add button on it.
* When the add button is clicked a modal should pop up with a form on it.
* The form should include team name, and add team members email addresses.
* the modal should have a create team and cancel button.
* Once the create team button is clicked the user is redirected to the new team page.
* If the cancel button is clicked the team is not created.

## READ TEAM:
As a user on a team, I want to be able to view a team and its members.

Acceptance Criteria:
* As a user I should be able to click on a team in my Teams drop down and be redirected to that teams page.
* On the teams page I should see its members, and projects.
* I should see the team name at the top of the screen with a drop down with buttons to update and delete.


## UPDATE TEAM:
As a team creator, I want the ability to update the associated members of a team or delete a team.

Acceptance Criteria:
* As a team creator I should see a button to add new team members.
* Once the add members button is clicked a modal should appear with a form.
* The form should include an input for email addresses and a send button at the bottom
* Clicking anywhere outside of the modal will close the modal and reset anything inside of it if opened again.
* Once the send button is clicked on the modal the modal is closed and the user is back on the team page.

## DELETE TEAM:
As a team creator, I want to be able to delete a team that is no longer needed.

Acceptance Criteria:
* As a team creator I should see a drop down on the team page that includes a button for delete team.
* If the delete team button is clicked a modal will appear asking if the user is sure they want to delete the team.
* On the modal the user should see a cancel and delete button.
* If the delete button is clicked the team is deleted and the user is redirected to the dashboard or home page.
* Clicking anywhere outside the modal will close the modal.

# Task Comments:

## CREATE AND READ COMMENT:
As a user, I want to create a comment on a task to provide feedback or collaborate with team members.

Acceptance Criteria:
* As a user I should see an add comment button on the tasks page
* Clicking the add comment button should pop up a modal with the task details such as task name, assinged user name, due date, description and comments.
* The user should see a text area where they can input the details of their comment and an add button.
* Upon clicking the add button the comment is added onto the task as the user should be able to see it in the modal.

## DELETE COMMENT:
As a user, I want to be able to delete my comments on tasks.

Acceptance Criteria:
* A user should be able to click the comments button and pop up a modal with the task details such as task name, assinged user name, due date, description and comments.
* Upon hovering over their owned comment the user should see a delete comment button.
* Clicking the delete comment button will delete the comment and the user should see the comment deleted on the modal.

# User-Friendly Interface:

## INTUITIVE NAVIGATION:
As a user, I want the Asana clone to provide an intuitive and user-friendly interface, making it easy for me to navigate and manage my projects and tasks.

Acceptance Criteria:
* The interface should have clear navigation menus and buttons.
* The layout and design should be visually appealing and consistent.
Common actions and functionalities should be easily discoverable.

## EASY PROJECT AND TASK MANAGEMENT:
As a user, I want the Asana clone to provide a user-friendly interface that allows me to easily create, update, and delete projects and tasks.

Acceptance Criteria:
* The project and task creation forms should be straightforward and easy to fill.
* Updating project and task details should be intuitive with clear edit options.
* Deleting projects and tasks should have clear confirmation prompts.