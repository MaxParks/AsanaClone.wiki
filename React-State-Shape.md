# Slices of State

## Landing Page, non logged in user
* state: {
> * session: {}
> * tasks: {}
> * projects: {}
> * teams: {}
> * comments: {}
> * user_team: {}
* }

## After Logging In and on homepage
* state: {
> * session: {
> > * user: {
> > > * userId: int,
> > > * firstName: string,
> > > * lastName: string,
> > > * email: string
> > * }
> *  },
> * projects: {
> > * projectId: {
> > > * id: int,
> > > * owner_id: int,
> > > * team_id: int,
> > > * name: string,
> > > * due_date: string,
> > > * description: string
> > * },
> > * projectId: {
> > > * id: int,
> > > * owner_id: int,
> > > * team_id: int,
> > > * name: string,
> > > * due_date: string,
> > > * description: string
> > * }
> * },
> * teams: {
> > * teamId: {
> > > * id: int,
> > > * name: string,
> > > * owner_id: int,
> > > * members: [{id: int, name: string}, {id: int, name: string}]}
> > * },
> > * teamId: {
> > > * id: int,
> > > * name: string,
> > > * owner_id: int,
> > > * members: [{id: int, name: string}, {id: int, name: string}]}
> > * }
> * },
> * tasks: {
> > * taskId: {
> > > * id: int,
> > > * name: string,
> > > * description: string,
> > > * assigned_to: int,
> > > * due_date: string,
> > > * completed: boolean,
> > > * project_id: int
> > * },
> > * taskId: {
> > > * id: int,
> > > * name: string,
> > > * description: string,
> > > * assigned_to: int,
> > > * due_date: string,
> > > * completed: boolean,
> > > * project_id: int
> > * }
> * },
> * comments: {}
> > * user_team: {}
> * }


## Clicking on a project
* state: {
*   session: {
    user: {
      userId: int,
      firstName: string,
      lastName: string,
      email: string
    }
  },
*   project: {
    projectId: {
      id: int,
      owner_id: int,
      team_id: int,
      name: string,
      due_date: string,
      description: string
    },
* teams: {
    teamId: {
      id: int,
      name: string,
      owner_id: int,
      members: [{id: int, name: string}, {id: int, name: string}]}
    },
* tasks: {
    taskId: {
      id: int,
      name: string,
      assigned_to: int,
      due_date: string,
      completed: boolean,
      project_id: int
    },
    taskId: {
      id: int,
      name: string,
      assigned_to: int,
      due_date: string,
      completed: boolean,
      project_id: int
    }
* comments: {}
* user_team: {}
 * },

## Clicking on a team
* state: {
*   session: {
    user: {
      userId: int,
      firstName: string,
      lastName: string,
      email: string
    }
  },
*   projects: {
    projectId: {
      id: int,
      owner_id: int,
      team_id: int,
      name: string,
      due_date: string,
      description: string
    },
    projectId: {
      id: int,
      owner_id: int,
      team_id: int,
      name: string,
      due_date: string,
      description: string
    }
  },
* team: {
    teamId: {
      id: int,
      name: string,
      owner_id: int,
      members: [{id: int, name: string}, {id: int, name: string}]}
* comments: {}
* user_team: {}
*   },

## Clicking add comment
* state: {
*   session: {
    user: {
      userId: int,
      firstName: string,
      lastName: string,
      email: string
    }
  },
*   project: {
    projectId: {
      id: int,
      owner_id: int,
      team_id: int,
      name: string,
      due_date: string,
      description: string
    },
* task: {
    taskId: {
      id: int,
      name: string,
      assigned_to: int,
      due_date: string,
      completed: boolean,
      project_id: int
    }
* comments: {
    commentId: {
      id: int,
      user_id: int,
      task_id: int,
      comment: string,
      created_at: string
    },
    commentId: {
      id: int,
      user_id: int,
      task_id: int,
      comment: string,
      created_at: string
    },
* user_team: {}
* }

## User Slice:

* users: An object representing the users in the system. The user ID is used as the key, and each user object includes properties such as id, firstName, lastName, password, email, and created_at.

## Project Slice:

* projects: An object representing the projects in the system. The project ID is used as the key, and each project object includes properties such as id, owner_id, team_id, name, due_date, description, created_at, and updated_at.

## Task Slice:

* tasks: An object representing the tasks in the system. The task ID is used as the key, and each task object includes properties such as id, name, description, assigned_to, due_date, completed, project_id, created_at, and updated_at.

## Team Slice:

* teams: An object representing the teams in the system. The team ID is used as the key, and each team object includes properties such as id, name, created_at, and updated_at.

## User-Team Slice:

* user_team: An object representing the relationship between users and teams. It maps user IDs to team IDs. Each entry includes properties such as user_id and team_id.

## Comment Slice:

* comments: An object representing the comments related to tasks. The comment ID is used as the key, and each comment object includes properties such as id, user_id, task_id, comment, and created_at.

## State Example:

```
state: {
  users: {
    [userId]: {
      id: userId,
      firstName: '',
      lastName: '',
      password: '',
      email: '',
      created_at: '',
    },
  },
  projects: {
    [projectId]: {
      id: projectId,
      owner_id: userId,
      team_id: teamId,
      name: '',
      due_date: '',
      description: '',
      created_at: '',
      updated_at: '',
    },
  },
  tasks: {
    [taskId]: {
      id: taskId,
      name: '',
      description: '',
      assigned_to: userId,
      due_date: '',
      completed: false,
      project_id: projectId,
      created_at: '',
      updated_at: '',
    },
  },
  teams: {
    [teamId]: {
      id: teamId,
      name: '',
      created_at: '',
      updated_at: '',
    },
  },
  user_team: {
    [user_teamId]: {
      user_id: userId,
      team_id: teamId,
    },
  },
  comments: {
    [commentId]: {
      id: commentId,
      user_id: userId,
      task_id: taskId,
      comment: '',
      created_at: '',
    },
  },
}

```
