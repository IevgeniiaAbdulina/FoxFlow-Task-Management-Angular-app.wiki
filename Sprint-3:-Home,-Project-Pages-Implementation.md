## Sprint 3: Home and Project Pages Implementation

🔧 Working with the Repository

- Create a new branch for the current sprint `release/home-project` from the previous sprint's branch `develop`.
- Merge all feature branches into the current sprint's branch.
- At the end of the sprint, create a pull request from the current sprint's branch `release/home-project` to the previous sprint's branch `develop`.
- Once the pull request has been reviewed and approved, merge the `release/home-project` branch into the `develop` branch.

### 1. Project Service [FOXFLOW-3-01]()
(HTTP requests, test with Postman, Firebase connection)

#### Requirements

- Set up Firebase test Collection for the `Project`
- Define `Project` model.
- Set up `project-service` to retrieve project data from the Firebase backend.
 - Create a method to get Project data.
 - Create a method to Add project.
 - Create a method to Rename project name.
 - Create a method to Delete project.

### 2. Task Service [FOXFLOW-3-02]()
(HTTP requests, test with Postman, Firebase connection)

#### Requirements

- Create a method to Add task.
- Create a method to Edit task title.
- Create a method to Delete task.

### 3. NgRx Project Store [FOXFLOW-3-03]()

#### Requirements 

- Create a Project Store.
- Create a Project Reducer. 
- Create a Project actions.
- Create a Project selectors.
- Create a Project effects.

### 4. Home Page Implementation [FOXFLOW-3-04]()

#### Requirements

- Home page view template
  - Sidebar:
    - "Home" button
    - Projects (list)
    - Team/Invite to FoxFlow (optional)

- Project view header
  - "Menu" icon button (show/hide sidebar)
  - "Create" primary button (create new project/task)
  - Search input field (optional)
  - "User" profile icon with dropdown button 
    - Dropdown:
      - User icon 
      - User name
      - User profile button (optional)
      - Settings/change language (optional)
      - Logout

- Greeting Section
  - Date now (Example: Tuesday, September 9)
  - Greeting title (Example: Good afternoon, Jane)
  - Projects (List of existing projects and "Create project" button)

### 5. Project view Header [FOXFLOW-3-05]() 

#### Requirements

- Project header element
  - Project icon (optional)
  - Project name
  - Actions icon bitton (Dropdown arrow)
  - Team members icons/"Add members" icon button

- Project Tabs
  - Table view tab
  - Kanban view tab
  - Dashboard view tab
  - "Add tab" icon button (optional)

### 6. List board view [FOXFLOW-3-06]()

#### Requirements

- Table:
  - Table header:
    - Name
    - Assignee
    - Due date

  - Table Section header:
    - "drag-and-drop" icon button
    - Open/close Section "arrow" icon button
    - Section title
    - Section actions icon button (Rename, Delete)

  - Table Section content:
    - Task row element (reusable component, read below)

  - "Add task" to this Section button

### 7. Kanban board view [FOXFLOW-3-07]()

#### Requirements

- Section column
    - Section title
    - "Add task" to this Section button
    - Section actions icon button (Rename, Delete)
    
- List of task cards
- "Add Section" button

### 8. Task details template  [FOXFLOW-3-08]() 

#### Requirements

- "Mark complete" task button
- Actions icon button (Delete task)
- Task title editable input field on focus
- Assignee member icon, add member dropdown menu
- Due date, add Due date button 
- Priority label, add priority label
- Description (textarea)
- Subtasks (list)
  - Task row element (reusable component, read below)
  - "Add subtask" bitton
- Comment section
  - member icon
  - Comment textarea field
  - Collaborators icons (add collaborators icon button)

### 9. Reusable components [FOXFLOW-3-09]()

#### Requirements

- "Create" primary button.
- "Add task" secondary button
- Due date icon button.
- Datepicker UI element.
- Assignee member icon button.
- Priority Label UI element. (optional)
- Project icon (optional)
- Completed task ✅ checkbox.

- Project Toolbar:
  - "Add task" secondary button
  - "Add section" button
  - "Filter" button (optional)
  - "Sort" button (optional)
  - "Search" button (optional)

- Task Card:
  - "mark task complete" icon button
  - Task title
  - Priority label
  - Assignee icon/button
  - Due date/button
  - "Edit" task icon button

- Task row element:
  - "drag-and-drop" icon button
  - "Expand subtasks" dropdown icon button (available only for tasks, not for subtasks)
  - "mark task complete" icon button
  - Task title
  - Assignee icon/button
  - Due date/button

- Drag-and-drop util function