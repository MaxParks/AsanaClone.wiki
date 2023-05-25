# User Authentication:
## Sign Up:
As a new user, I want to be able to sign up for an account so that I can access the project management features.

Acceptance Criteria:

* When logged out, I should see a "Get started" button next to the "Log in" button.
* Upon clicking the Get started button, I should be directed to the first half of a form.
* The page should include a form asking for the user's email.
* The "Sign up" button should be disabled when the email field is empty
* The email validation should check for the '@' symbol and a domain
* There should be a red error message under the input if email does not pass validation
* Clicking 'Sign Up' should direct user to the second half of the form
* The page should ask for the user's first name, last name and password
* All fields are required and the password must be at least 5 characters
* The continue button should be disabled if fields do not have input
* Upon clicking the 'ZenFlow' in the top left corner, user should be redirected back to the landing page
* Upon successful sign-up, I should be logged in and redirected to the dashboard or home page.

## Log in:
As a registered user, I want to be able to log in to my account securely to access my projects and tasks.

Acceptance Criteria:

* Upon clicking the "Log in" button, a modal pop-up should open that prompts for the Email Address and Password input boxes.
* In the log-in modal, an extra link or button is available with the label "Demo User". Upon clicking this "Demo User" button, the user will be logged into the "demo" account.
* Email must contain '@' and a domain and password must be at least 5 characters
* Continue button should be disabled if fields are empty
* I should be able to enter my email and password to log in.
* If email does not exist in the database or the password is wrong, there should be an error message in red text that says 'Email and/or password credentials are invalid
* If email or password does not pass validations, error messages should show below input after user tries to submit
* After successful login, I should be redirected to the dashboard or home page.

## Log out:
As a logged-in user, I want the ability to log out of my account to ensure the security of my information.

Acceptance Criteria:

* User profile in the navigation bar should have a dropdown menu containing full name, email, and a log out button
* After logging out, I should be redirected to the landing page

## Home page:
As a logged in user, I should have a home page that gives me an overview of my current tasks and projects

Acceptance Criteria:
* The navigation bar should say 'Home'
* The home page should greet the user and display the current date 
* I should see an overview of the tasks that I have due today
* Any completed tasks' checkmark should be green
* I should be able to add a task from this section
* I should see an overview of my current projects
* I should be able to add a project from this section

# Project:
## Create:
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

## Read:
As a user, I want to be able to view all my projects and their associated tasks.

Acceptance Criteria: 
* On the project overview, there should be a header with the project icon and project name
* If I am the owner of the project, I should see a dropdown icon
    * The dropdown icon should list ‘Edit project details’ and ‘Delete project’
* The main content section should have a div at the top with the project description on the left and the due date on the right
* The tasks list component should be rendered below this with the relevant project’s tasks

## Update:
As a owner of a project or the owner of the associated team, I want the ability to update project details, such as the project name, description, and due date.

Acceptance Criteria: 
* As a owner of a project or the owner of the associated team, I should be able to click the ‘Edit project details’ button from the dropdown
* There should be a modal with a title of ‘Project Details’
* There should be inputs ‘Name’,  ‘Due date’, and ‘Description’
* The user should not be able to edit the team or owner
* Name and description should be required
* When changes are saved, the updated details should be reflected in the project overview

## Delete:
As a owner of a project or the owner of the associated team,, I want to be able to delete a project that is no longer needed.

Acceptance Criteria:
* As a owner of a project or the owner of the associated team, I should be able to click the ‘Delete project’ button from the dropdown
* A modal should pop up with the title ‘Delete the “project name” project?’
*  There should be a message warning that all associated tasks will be deleted
* There should be cancel and delete buttons
* Confirming the deletion should permanently remove the project and its associated tasks
* Deleting should redirect to the current user’s home page

# Task:
## Create:
As a team member in a project, I want to create a new task within a project.

Acceptance Criteria:

* On the home page, there should be an "Click here to add a task..." button in the 'My Tasks' section
* On the project overview, there should be an "Add Task" button
* Once the "Add Task" button is clicked, a modal should appear
* The modal should have a form with a title of 'New Task' and fields including task name, assigned user, project, due date, and description
* The project input should drop down all projects associated with the user
* Assignee's should drop down all team members in a project. If no project has been selected yet, the field should not be editable
* Project is the only required field
* The due date should be in MM/DD/YYYY format
* There should be a button on the modal to create the task, which is disabled when the form is missing the project input.
* After creation, the task should be visible in the project's task list
* After creation, the task should be visible in the 'My Tasks' home page overview of the person it was assigned to if the due date is today
* After creation, the task should be visible in the 'My Tasks' overview of the person it was assigned to

## Read:
As a user, I want to view all my tasks, including their name, associated project, and due date.

Acceptance Criteria:

* The user should be able to click the "My Tasks" button on the sidebar and be redirected to the tasks page
* The tasks page should show a navigation bar titled 'My Tasks' with main content featuring a to-do list and a collapsed done list
* The table should include the task name, the project associated, and the due date (if there is one)
* If you are the owner of a task, you should have three dots on the far right to edit or delete the task
* If you are not the owner of a task, you should not see the three dots to edit or delete

## Update:
As the owner of a task or the owner of the associated project, I want the ability to update task details, such as the task name, assignee, description, and the due date.

Acceptance Criteria:

* The owner of the task or the associated project should be able to click on the three dots on a task to edit
* Once the "Edit Task Details" button has been clicked, a modal with a form will appear.
* The edit task details form will include task name, assigned member, due date, description, and a button for saving the update.
* The assignee should drop down all team members in the associated project
* If the user tries to save without a name, a red error message will appear
* Once the user clicks the save button, the modal will close, and the newly updated information will be shown.

## Delete:

As the owner of a task or the owner of the associated project, I want to be able to delete a task that is no longer relevant or needed.

Acceptance Criteria:

* The owner of a task or the owner of the associated project should see a drop-down menu including "Edit Task Details" and "Delete Task".
* If the user clicks "Delete Task", a modal will appear asking the user if they are sure they want to delete the task, along with "Delete" and "Cancel" buttons.
* If the user clicks the "Delete" button, the task will be deleted, and the user will be redirected to the tasks or project page.

# Team:

## Create:
As a user, I want to create a new team to collaborate with specific members.

Acceptance Criteria:

* The user should see a "Teams" list on their side bar that has an "Add" button.
* When the "Add" button is clicked, a modal should pop up with a form.
* The form should include a team name and the ability to add team members by entering their email addresses.
* The modal should have "Create Team" and "Cancel" buttons.
* Once the "Create Team" button is clicked, the user is redirected to the new team page.
* If the "Cancel" button is clicked, the modal gets closed and no team is created.

## Read:
As a user on a team, I want to be able to view a team and its members.

Acceptance Criteria:

* As a user, I should be able to click on a team in my "Teams" drop-down and be redirected to that team's page.
* On the team's page, I should see its members and projects.
* I should see the team name at the top of the screen.
* As a user, I should be able to create a new project from this overview
* If I am the owner of the team, I should see icons to add team members
* If I am the owner, I should see a dropdown menu to delete the team

## Update:
As the owner of a team, I want the ability to update the associated members of a team or delete a team.

Acceptance Criteria:

* As a team creator, I should see a button to add new team members.
* Once the "Add Members" button is clicked, a modal should appear with a form.
* The form should include an input for email addresses and a "Save" button at the bottom.
* Clicking anywhere outside of the modal will close the modal and refresh the inputs
* Once the "Save" button is clicked on the modal, the modal is closed, and the user is back on the team page.

## Delete:
As the owner of a team, I want to be able to delete a team that is no longer needed.

Acceptance Criteria:

* As an owner, I should see a drop-down on the team page that includes a button to delete the team.
* If the "Delete Team" button is clicked, a modal will appear asking if the user is sure they want to delete the team.
* On the modal, the user should see "Cancel" and "Delete" buttons.
* If the "Delete" button is clicked, the team is deleted, and the user is redirected to the dashboard or home page.
* Clicking anywhere outside the modal will close the modal.
* Deleting a team should not delete the associated projects, but reassign all tasks to the owner of the project
* Project will no longer be associated with a team and be on the user's side bars still

# Task Comments:
## Create & Read:
As a user, I want to create a comment on a task to provide feedback or collaborate with team members.

Acceptance Criteria:

* As a user, I should be able to click on any task and open it's details and comments
* There should be a text area at the top of the comments where the user can type a comment and send it
* The new comment should appear at the top of the comments list
* The comments section should be a max height and scrollable

## Delete:
As a user, I want to be able to delete my comments on tasks.

Acceptance Criteria:

* Upon hovering over their owned comment, the user should see a "x" button
* Clicking the "x" button will make a 'Delete Comment' button appear
* If the user delete's the comment, it will disappear from the tasks comments

# User-Friendly Interface:

## Intuitive Navigation:
As a user, I want ZenFlow to provide an intuitive and user-friendly interface, making it easy for me to navigate and manage my projects and tasks.

Acceptance Criteria:

* The interface should have clear navigation menus and buttons.
* The layout and design should be visually appealing and consistent.
* Common actions and functionalities should be easily discoverable.

## Easy project and task management:
As a user, I want ZenFlow to provide a user-friendly interface that allows me to easily create, update, and delete projects and tasks.

Acceptance Criteria:

* The project and task creation forms should be straightforward and easy to fill.
* Updating project and task details should be intuitive with clear edit options.
* Deleting projects and tasks should have clear confirmation prompts.