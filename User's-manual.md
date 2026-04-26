### Proyectero User's Manual

## On user accounts

Having a user account is mandatory in order to be allowed to use the application. When you land in the project page at _<organization's url>/proyectero_, You'll be notified about proceeding with authentication. The authentication widget is at top-right of the screen. In case you already registered and have an active user session in your browser, authentication is not needed and the dashboard items will show, with a list of projects assigned to your account.

### Registration

New users must register, clicking the "Sign up" button in the authentication drop-down menu of the app's upper panel. The app redirects to a user data form; once you submit it, you'll be redirected to the landing page. If the verification process is done, (email verification and/or admin approval) you can then go on at the authentication menu and click log-in to access the app with your credentials.

### On email verification

If email verification is active, new users should receive a mail from the app with the link to verify the account. The url has a one-time token attached that will complete the verification process once the link address is opened in a browser.

### On admin approval for new users

If this feature is active in the app configuration, new users must wait for administrator approval (managed trough the application's default administrative dashboard) before log-in. This means that registration in this case is not enough for the users to log-in successfully.

### Login

If you completed the registration process and have a verified mail and admin approval (in case the apps deployment implements them), you can click the log-in button at the top-right authentication menu. You'll be redirected to the log-in form; when you submit your credentials and they are OK, the app will redirect to the landing page with the user dashboard.

## A general view of the user dashboard

The user dashboard is placed at the landing page workspace, available for logged-in users. It is divided in three sub-panels, from left to right: Project list sub-panel, Project information sub-panel and User actions sub-panel.

Note: in order to have access to all the dashboard information, you need an active project; this is done by clicking in one project from the left sub-panel list. Project selection remains as long as the browser session is not closed or a new project is clicked.

### Project list sub-panel

Is a simple list of projects associated with your user account. In the top of the list are those projects you were added as administrator, in the middle, a list projects your user is assigned to as team member. Finally, there is a _New_ section, with a link to the project creation action.

### Project information sub-panel

In this section the app places core information of the active project, such as users, budget, start time, status, progress, and so on.

### User actions sub-panel

This section shows available actions for the user and the active project. It is divided in admin and team actions, given that some actions on the project are reserved to administrative users.

## Managing projects

A project is the core object of the application. Proyectero supports the common object operations as create, edit and remove

### Creating a project

You create a project by clicking in dashboard's left panel, at the _New_ section, on the _New project_ link. It will open a creation form tu put general project information such as name, organization and description. When you accept the form with _Submit_, a new project is created and assigned to you with admin privileges.

### Selecting a project as active

Before you start to work with project planning, you must select a project as active. This is done by clicking on any project that is listed in the application dashboard. Once you clicked a project, it will be set as the active project for your user session. You can change to any listed project by just clicking an item in the projects list. You will be prompted about the change. Any actions you select at application level will affect the active project in the user session.

### Editing and/or removing a project

Project edition is done by opening the project edit form at the dashboard. If you click the _Project edit_ link at the right panel, it will open an edit form. Project removal is done in the same form, clicking the _check to delete_ checkbox at the bottom of the form, and pressing the _Submit_ button.

### Adding and removing project administrators

By default, only the user that created the project is set as administrative. To add more admins, you must fill a form, which you can access by clicking in the Add administrators link at the right panel, from the menu section reserved for administrators (only available for admins). To add admins, type a list of their emails separated by ";" and click on _Submit_. You'll be prompted about the number of admins added. The admin removal uses the same mechanism (a list of emails), and is available clicking on _Remove admins_ at the same menu.

### Adding and removing project team members

The same procedure used for adding or removing admins, but clicking at _Add team_ and _Remove team_. This is an important action, because if you don't add team members to your projects, you'll not be able to assign tasks to at least one member, and as of now, task assignment is mandatory.

## A project's structure from the proyectero point of view

Any kind of project life-cicle could be wrapped by phases and stages. You can adapt your project planning stage structure to the way Proyectero stores planning entities. The main entity of Proyectero is the _project_, to which belongs a set of at least one _phase_. Following are _stages_, which in turn must belong to a phase, in a tree structure. At the deepest level of the tree are _tasks_, which must belong to a stage. This means that you need at least one phase and one stage to define your first project task. Wheter your project has a waterfall life-cyle model or another approach (even Agile), you'll need to map your planning structure to the application entity model as defined before to manage the project schedule.

### Phases

A _phase_ is a child from a set of children of a project. It is, in turn, parent of a set of one or more stages. You can manage CRUD operations on phases by clicking on phases link at the right panel of the dashboard.
The grid for phases is an interactive table that lets you create, view, modify and delete these objects from the selected project. It has a search widget also that we'll cover later, which is the same for many project entities.

To add a phase to the project, click the _+Create_ button at the top of the grid; it will open a create form to provide general information about the phase, like name, a tag and a text box for a long description. Click on Submit to accept changes.
The phases grid also provides edit and delete forms which are accesible at each phase row. By accepting each form the changes will be persistent.

### Stages

Stages belong to phases and are the containers for our tasks. The stage management is similar to phases, in the sense that user interface provides the same features: you can add, view, modify and remove any stage that belongs to the active project. Link to the Stages grid is also at the right panel of the dashboard.

When you create or modify a stage, you must also select a phase from the drop-down widget at the form, otherwise the form will not validate.

## Tasks

_Tasks_ the other core feature of Proyectero; they are used to draw diagrams and make estimations, and also can be linked together to have a control of task precedence and draw task paths.
The management of tasks is done the same as with phases and stages. They also have a task grid you can access from the dashboard, with the Tasks link.

### Creating a task

A task is composed of a series of attributes, like name, label and description; also, it specifies start-time, status, and end-time. Other attributes are a list of team members assigned to it (mandatory). You must select at least one member assigned to the task to create or modify it. The task form also provides a way of specifying the task estimated duration in different time units, like days and hours. If you don't load the minimum values needed to specify a task, the form will return a set of validation error messages.

### Task details, edition and removal

In the same fashion as with other project elements like phases or stages, tasks can be retrieved for details, and also edited or removed. All this can be made at the tasks grid, the +New button at the top of the grid allows to add a task, the details, edit and delete buttons are placed at the right of each task row at the grid.

### Reporting task status

Each row at the tasks grid shows a _Report_ link that opens a form to submit advance on the selected task. An advance report can be just information on the progress but also it is possible to change the task status in case the task is done. This report will be stored as a new entry at the project log that we'll discuss later.

### Search and filter tasks

All object grids implement a search tool which is placed at the top of the table. This can be used to search or filter any group of tasks for a given criteria. For example, if you want to filter only tasks with status done, you must enter the following at the search box:

`status==done`

The search syntax also supports multiple criteria with logical operators, for example:

`status==done or status==in_progress`

Note: current search implementation covers a few cases, because it uses default framework configuration, not the extended features.

## The Kanban board

There is a Kanban board for each project that any member can access by clicking on Kanban board at the right panel of the dashboard, at the Team members section. Each stage has its own board, so you'll be asked to specify one. Once you select the board, it is displayed. There's nothing new in a Proyectero Kanban board, currently, it only allows to check the state of the tasks for the stage; a task state in the kanban board can be one of _to do_, _in progress_ and _done_. Task status is changed at the tasks grid, as seen previously.

## The project log

You can manage your project log entries with this tool that you can access at the right panel, in the Team members actions section. The log tool in nothing but another grid of records in which you can search, add, edit, remove and view each entries of the log.

### Adding entries to the log

A log's entry has title, body, an automatically date and time set; you can link the log to a given task, with a drop down menu; you can use tags to identify the entry, that you can use later to classify them.

### Watching the log

To watch a particular log entry, use the _Details_ button at the right of the log grid.

### Filtering logs

The log grid supports searches in the same fashion as discussed in the tasks section. For, example, if you want to retrieve only log entries with a "finished" tag, you could do:

`tags==finished`

Or you could look for an entry with a given title:

`title=="Issues with front-end compatibility"`

## Linking tasks together

You might want to link tasks to each other, since that can give you information about the project structure, which one depends on other tasks and so forth. For example, this can be useful at the time of producing charts. To achieve this, there is a _Link tasks_ feature that you can access by clicking at the link with the same name at the right panel, in the Team actions section. _See The links grid_ to learn how adding links is done in Proyectero.

### The links grid

The Link task feature is another grid tool. You'll see a table with all links that were created for the active project. To link two tasks, first go to the _Add link_ action at the top of the table. In the form, you must select both the parent and child tasks from the drop-down menus. If you choose a self-reference or try to re-link two tasks that are linked already, you'll get a validation error. To maintain the task links, you can use the grid panel to delete or ask for link details.

## Wideband-delphi

Wideband-delphi is a multi-round based technique that allows to estimate project tasks with help of a group of experts. This method can be applied to your project to estimate tasks trough a special panel.

### The wideband-delphi panel

The wideband-delphi panel allows project admins to start estimation sessions and team members assigned to the estimation process to fill progressively each estimation for the different rounds. It also allows to follow the status of the process. To access the Wideband-delphi panel, you can click on _Wideband-delphi_ at the team members actions of the right panel at the dashboard. Both team and admins can access the view from the same link.

### Starting a wideband-delphi session for a task

As admin, you can start a _delphi session_ for a given task; from the wideband-delphi panel, click on _start_ for the selected task to start. It will open a delphi session form where you must provide information on the way the session will be performed; it involves setting some values as for example:

* specify a list of team members that will participate
* number of _"rounds"_ that the delphi session will have (consecutive estimations)
* days, hours and minutes that will take each round (round deadlines)

When you submit the delphi configuration form, the session for the task will stay open until all round deadlines are reached. Also, the delphi panel will show two tables, one for tasks without delphi sessions, other for tasks with delphi sessions open or finished.

### Following a session as team assigned to the task

When you enter the Wideband-delphi panel, you'll see the table that stores a list delphi sessions to which you were assigned. The task row shows how many rounds the session have and the current round. If you refresh the page, time for the session will be updated. After filling an estimation round form (next section), when you update the panel, you may find a new round to complete available, until the session-wide deadline is reached.

### Estimation round of a task

In the column that informs the status of the round, if the value is _False_, you can click on it to open a form to submit the estimation. Once you submit an estimation for the task at the current round, you'll return to the delphi panel, where you can follow the session status.

### Processing delphi estimations

New Wideband-delphi sessions must be calculated once they are completed to provide a total estimation for each task. For this, the Wideband-delphi panel has a link _Update project estimations_ that will apply new delphi estimations to the project tasks.

### Estimations grid

For admins, the Wideband-delphi panel has a action called _Estimations grid_ which will open a list all estimations added by the team. The list shows information on the task name, round the estimation belongs to, and the estimation values. Also, it provides a search box similar to other views discussed before.

## Budget

Proyectero includes a budget panel, in which you can manage all project budget entries. The view works as other grids we discussed. To access the budget panel, click on _Project budget_ from the right panel at the dashboard, in the admins section. The grid calculates the total budget for the project and shows it at the bottom of the table each time you enter to the panel. To add a budget entry, clik on the plus sign at the top of the table. The budget item form will appear so you can load all relevant entry information, such as an identifier name for the entry, a description, a cathegory (services, purchases, staff, other); you can also load start and end date of the budget entry, quantity and amount per unit. Once you submit the entry form, the item will be stored and the budget table will be updated with the last values. The budget panel also provides a search mechanism which works the same way as others.

## Drawing diagrams

The application provides different ways to plan, administrate and analyze the project during its life-cycle. There are Gantt diagrams, Critical Path Method diagrams, and and S-Curve diagram. All diagrams are autogenerated with current project's data.

### Gantt

To open an autogenerated Gantt diagram for your selected project, click on _Gantt's diagram_ at the dashboard's top-right panel. You'll be redirected to the Gantt diagram for the current project. The Gantt tool allows to navigate vertically to see the task order and horizontally to follow the project timeline.

### CPM

CPM autogeneration is available clicking on _Critical Path Method_ at the top-right dashboard's panel. When the view shows the diagram, you'll see two sections, the upper containing the CPM diagram, the lower containing a table with the different values for each task: early and late start and finish (ES, EF, LS, LF), and slack.

### S-curve

Projectero has an auto-built S-Curve diagram that will be created automatically with project data. First, you must click on _S-Curve_ at the dashboard's top-right panel. Then, a params form is opened where you must load the time boundaries for the graph. It defaults to all the project, from start date to end date. When you submit the form, an S-Curve diagram will show with the planned progress and the actual project progress.

## On Role-based access control

There are two kinds of roles from an operational user point-of-view:

Admins: these users have total control of a project contents. The role allows to add and remove other users from the project, add, modify or remove any entity that can be controlled trough the dashboard like budget, tasks, delphi sessions, and so forth.

Team: these users have access to only a subset of actions which are specified at the design level to be performed by project team members. Some of them are: update the status of a task, check the task list and task details, check the Wideband-delphi sessions list and fill estimation forms, generate diagrams, and others.

From the sysadmin point-of-view, app administration can be performed trough the py4web dashboard app; this is detailed at the Admin manual