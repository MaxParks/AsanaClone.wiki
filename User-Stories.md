
# User Authentication:

## SIGN UP:
 As a new user, I want to be able to sign up for an account so that I can access the project management features.

Acceptance Criteria:
I should be able to provide my desired email, and password to create a new account.
Upon successful sign-up, I should be redirected to the dashboard or home page.

## LOGIN:
As a registered user, I want to be able to log in to my account securely to access my projects and tasks.

Acceptance Criteria:
I should be able to enter my email and password to log in.
After successful login, I should be redirected to the dashboard or home page.

## LOGOUT:
As a logged-in user, I want the ability to log out of my account to ensure the security of my information.

Acceptance Criteria:
I should be able to click on a "Logout" button or link.
After logging out, I should be redirected to the login page or a logged-out state.

# Project Management:

## CREATE PROJECT:
As a user, I want to create a new project so that I can organize my tasks and collaborate with team members.

Acceptance Criteria: 
* There should be ‘Create Project’ buttons in the current user’s home page and the team overview
* Upon clicking the ‘Create Project’ button, the user should be navigated to the first half of a form
* The first part of the form should have a title ‘Create a new project’ and two inputs: ‘Project Name’ and ‘Select a Team’
* Project name has validation: ‘Project name is required’
* There should be a button ‘Continue’ that is disabled if validations are not met
* This button should take you to another window that is the second part of the form
* The second part of the form should have a title ‘Add the details’, a text area input ‘Project Description’, and a date input ‘Due Date’
* The Project Description and Due Date inputs are not required
* The due date input should have validations: ‘Must be in MM/DD/YYYY format’ and ‘Date cannot be in the past’
* There should be a button at the bottom of the form that says ‘Go to project’
* All validation messages should show under each field in red text
* After creation, should redirect to the project overview 
* The project should now be visible in the project list

## READ PROJECT:
As a user, I want to be able to view all my projects and their associated tasks.

Acceptance Criteria: 
* On the project overview, there should be a header with the project icon and project name
* If I am the owner of the project, I should see a dropdown icon
    * The dropdown icon should list ‘Edit project details’ and ‘Delete project’
* The main content section should have a div at the top with the project description on the left and the due date on the right
* The tasks list component should be rendered below this with the relevant project’s tasks

## UPDATE PROJECT:
As the owner of a project, I want the ability to update project details, such as the project name, description, and due date.

Acceptance Criteria: 
* I should be able to click the ‘Edit project details’ button from the dropdown
* There should be a modal with a title of ‘Project Details’
* There should be inputs ‘Name’,  ‘Due date’, and ‘Description’
* The user should not be able to edit the team or owner
* Name and description should be required
* When changes are saved, the updated details should be reflected in the project overview

## DELETE PROJECT:
As the owner of a project, I want to be able to delete a project that is no longer needed.

Acceptance Criteria:
* I should be able to click the ‘Delete project’ button from the dropdown
* A modal should pop up with the title ‘Delete the “project name” project?’
*  There should be a message warning that all associated tasks will be deleted
* There should be cancel and delete buttons
* Confirming the deletion should permanently remove the project and its associated tasks
* Deleting should redirect to the current user’s home page


# Task Management:

## CREATE TASK:
As a user, I want to create a new task within a project.

Acceptance Criteria:
I should be able to provide a task name, description, due date and user it is assigned to.
After creation, the task should be visible in the project's task list.

## READ TASK:
As a user, I want to view all my tasks including their title and the due date.

Acceptance Criteria:
I should be able to access the list of user tasks from the My Tasks tab.
Clicking on a task should display its details, such as name, description, due date, completion status.

## UPDATE TASK:
As a user, I want the ability to update task details, such as the task name, description, due date and completion status.

Acceptance Criteria:
I should be able to access the task settings or edit mode.
I should be able to modify the task name, description, due date and completion status.
Changes should be saved and reflected in the task details.

## DELETE TASK:
As a user, I want to be able to delete a task that is no longer relevant or needed.

Acceptance Criteria:
I should be able to access the task settings or delete mode.
Confirming the deletion should permanently remove the task from the project.

# Team Management:

## CREATE TEAM:
As a user, I want to create a new team to collaborate with specific members.

Acceptance Criteria:
I should be able to provide a team name.
After creation, the team should be visible in the team list.

## UPDATE TEAM:
As a user, I want the ability to update the associated members of a team.

Acceptance Criteria:
I should be able to modify the members of a team.
Changes should be saved and reflected in the team details.

## DELETE TEAM:
As a user, I want to be able to delete a team that is no longer needed.

Acceptance Criteria:
I should be able to access the team settings or delete mode.
Confirming the deletion should permanently remove the team and it's associated members.

# Task Comments:

## CREATE COMMENT:
As a user, I want to create a comment on a task to provide feedback or collaborate with team members.

Acceptance Criteria:
I should be able to add a comment to a task.
The comment should be associated with the task and visible to other team members.

## UPDATE COMMENT:
As a user, I want the ability to edit my comments on tasks.

Acceptance Criteria:
I should be able to access the comment settings or edit mode.
I should be able to modify the comment content.
Changes should be saved and reflected in the comment.

## DELETE COMMENT:
As a user, I want to be able to delete my comments on tasks.

Acceptance Criteria:
I should be able to access the comment settings or delete mode.
Confirming the deletion should permanently remove the comment from the task.

# User-Friendly Interface:

## INTUITIVE NAVIGATION:
As a user, I want the Asana clone to provide an intuitive and user-friendly interface, making it easy for me to navigate and manage my projects and tasks.

Acceptance Criteria:
The interface should have clear navigation menus and buttons.
The layout and design should be visually appealing and consistent.
Common actions and functionalities should be easily discoverable.

## EASY PROJECT AND TASK MANAGEMENT:
As a user, I want the Asana clone to provide a user-friendly interface that allows me to easily create, update, and delete projects and tasks.

Acceptance Criteria:
The project and task creation forms should be straightforward and easy to fill.
Updating project and task details should be intuitive with clear edit options.
Deleting projects and tasks should have clear confirmation prompts.