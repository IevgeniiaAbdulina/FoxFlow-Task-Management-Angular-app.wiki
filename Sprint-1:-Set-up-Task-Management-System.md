## Sprint 1: Repository Setup, Project Management, Firebase Integration, and Development Environment Configuration 😊


In the first sprint, the team will focus on setting up the project repository, establishing effective project management using a task board, integrating with Firebase for database, Authentication, and Hosting, and configuring the development environment with a Angular, TypeScript, ESLint, Prettier, Husky, and  Jasmine/Karma for testing. 😎 

### Working with the Repository 📁

- Create a `develop` branch from the `main` or `master` branch.
- For each task, create a new branch from the `develop` branch, make the changes, and create a pull request to merge the changes back into the `develop` branch after a code review. Multiple issues can be combined into a single pull request. 🔄

## Repository rules

- The Team Lead creates a GitHub repository and invites all teammates.
- Development happens in branch **`develop`**. The **`main`** branch stays with README until release.
- Keep **commit history** clean and follow the RS School commit convention.
- Deploy to GitHub Pages, Netlify, Vercel, Render, or similar.
- After the deadline, open a **PR from `develop` to `main`**.
- In the PR description include:

  - the **feature list** with **your points** for each item (total **must not exceed 600**),
  - the **deploy link**. If there is no deploy - explain why and add a **video** that shows all features,
  - for teams with a backend: add a backend folder in the repo or a link to its repository.

- After the deadline, **make the repository public** if it was private.

***

### 1. ✅ Repository Setup 🧐

### 2. ✅ Task Board Setup (GitHub Projects) 📋

### 3. Development Environment Configuration (required, 0 points) ⚙️ [FOXFLOW-1-01](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Environment-Configuration)

- Set up and configure an Angular project, supporting both development and production build modes. 📦
- Configure TypeScript to enforce strong typing and improve code quality throughout the project. 🧮
- Set up ESLint to enforce consistent coding styles and identify potential issues in the codebase. 📏
- Configure Prettier to automatically format code, ensuring a consistent and readable code style. ✨
- Initialize Husky to manage Git hooks, automating tasks such as code formatting and linting checks during the commit process. 🐕
- Configure Lint-Staged & Sheriff - Clear coding guidelines for a clean and consistent codebase. 🧪

### 4. Development Scripts 🖊️ [FOXFLOW-1-02](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Scripts)

- Create a script for running ESLint across the codebase, enabling quick and efficient identification of coding style issues and potential errors. 🐞
- Create a script for running Prettier across the codebase, simplifying code formatting and ensuring uniform code style.  🎨
- Create a script for running Jasmine/Karma tests, streamlining the process of executing tests and generating reports (test coverage) on test outcomes.  🧾

### 5. Comprehensive README 📝 [FOXFLOW-1-03](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Comprehensive-README)

- Add a thorough README file in the repository, describing the project, its purpose, and the technology stack used. 📘
- Clear README with run steps, env variables, and architecture diagram.  - **20 pts**
- Performance budget in README + measured Lighthouse gains. - **20 pts**

### 6. Backend & Data Persistence – up to 80 pts 💻

- Firebase project. [FOXFLOW-1-04](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Backend-&-Data-Persistence#issue-foxflow-1-01-create-firebase-project) - **40 pts**  💼
-  App Hosting Firebase [FOXFLOW-1-05](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Backend-&-Data-Persistence#issue-foxflow-1-03-implement-app-hosting-firebase)

### 7. Internationalization – up to **20 pts** [FOXFLOW-1-06](link)

- Two languages using Angular i18n or ngx-translate.


### Useful Links and Resources 🔗

1. [Angular - Getting started](https://angular.io/guide/quickstart) 🅰️
2. [TypeScript - Getting started](https://www.typescriptlang.org/docs/handbook/typescript-tooling-in-5-minutes.html) 📏
3. [Angular Material UI component library](https://material.angular.io/components/categories)
4. [My favorite Angular Setup in 2025](https://dev.to/this-is-angular/my-favorite-angular-setup-in-2025-3mbo) by Rainer Hahnekamp.