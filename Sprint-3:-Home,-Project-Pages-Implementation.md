## Sprint 3: Home and Project Pages Implementation

🔧 Working with the Repository

- Create a new branch for the current sprint `release/home-project` from the previous sprint's branch `develop`.
- Merge all feature branches into the current sprint's branch.
- At the end of the sprint, create a pull request from the current sprint's branch `release/home-project` to the previous sprint's branch `develop`.
- Once the pull request has been reviewed and approved, merge the `release/home-project` branch into the `develop` branch.

### 1. Project Service [FOXFLOW-3-01](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki)
(HTTP requests, test with Postman)

#### Requirements

- Set up Firebase test Collection for the `Project`
- Define `Project` model.
- Set up `poroject-service` to retrieve project data from firebase backend.
 - Create method to get Project data.
 - Create method to Add project.
 - Create method to Rename project name.
 - Create method to Delete project.

### 2. Task Service [FOXFLOW-3-02]()
(http requests, test with Postman)

#### Requirements

- Create method to Add task.
- Create method to Edit task title.
- Create method to Delete task.

### 3. NgRx Project Store [FOXFLOW-3-03]()

#### Requirements 

- Create a Project Store.
- Create a Project Reducer. 
- Create a Project actions.
- Create a Project selectors.
- Create a Project effects.

### 4. Home Page Implementation [FOXFLOW-3-04](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki)

#### Requirements

- Home page view template
- Project view header

Sidebar 
Home button
Projects list
Team (optional)
Header
On the left side 
"Menu" icon button (show/hide sidebar)
"Create" button (create new project/task)
On the right side 
"User" icon button 
"Add" members icon button

##### 2. 

##### 3. 

Home page view template + Project view header
Project view template List board
Project view Kanban board
Task details template
Reusable components
Project Services (http requests, test with Postman) (1 )
get project data from firebase
Add project
Rename project name
Delete project
Task Service (http requests, test with Postman)
Add task
Edit task
Delete task

NgRx Store 
Project Store
Project Reducer 
Project actions
Project selectors
Project effects