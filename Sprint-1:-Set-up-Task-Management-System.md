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

### 3. Backend & Data Persistence – up to 80 pts 💻

- Firebase project. [FOXFLOW-1-01](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Backend-&-Data-Persistence#issue-foxflow-1-01-create-firebase-project) - **40 pts**  💼
- OAuth Firebase. [FOXFLOW-1-02](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Backend-&-Data-Persistence#issue-foxflow-1-02-implement-oauth-firebase) - **20 pts** 🔐
-  App Hosting Firebase [FOXFLOW-1-03](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Backend-&-Data-Persistence#issue-foxflow-1-03-implement-app-hosting-firebase)
- Realtime features Firestore realtime [FOXFLOW-1-04] - **20 pts** 🔄


### 4. Development Environment Configuration (required, 0 points) ⚙️

- Set up and configure an Angular project, supporting both development and production build modes. [FOXFLOW-1-05](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Environment-Configuration) 📦
- Configure TypeScript to enforce strong typing and improve code quality throughout the project. [FOXFLOW-1-06](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Environment-Configuration) 🧮
- Set up ESLint to enforce consistent coding styles and identify potential issues in the codebase. [FOXFLOW-1-07](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Environment-Configuration) 📏
- Configure Prettier to automatically format code, ensuring a consistent and readable code style. [FOXFLOW-1-08](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Environment-Configuration) ✨
- Initialize Husky to manage Git hooks, automating tasks such as code formatting and linting checks during the commit process. [FOXFLOW-1-09](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Environment-Configuration) 🐕
- Configure Lint-Staged & Sheriff - Clear coding guidelines for a clean and consistent codebase. [FOXFLOW-1-10](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Environment-Configuration) 🧪


### 5. Development Scripts 🖊️

- Create a script for running ESLint across the codebase, enabling quick and efficient identification of coding style issues and potential errors. [FOXFLOW-1-11](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Scripts) 🐞
- Create a script for running Prettier across the codebase, simplifying code formatting and ensuring uniform code style. [FOXFLOW-1-12](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Scripts) 🎨
- Create a script for running Jasmine/Karma tests, streamlining the process of executing tests and generating reports (test coverage) on test outcomes. [FOXFLOW-1-13](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Development-Scripts) 🧾

### 6. Comprehensive README 📝

- Clear README with run steps, env variables, and architecture diagram. [FOXFLOW-1-14](description) - **20 pts**
- Performance budget in README + measured Lighthouse gains. [FOXFLOW-1-15](description) - **20 pts**
- Add a thorough README file in the repository, describing the project, its purpose, and the technology stack used. [FOXFLOW-1-16](description) 📘
- Clearly document all available scripts (e.g., for running ESLint, Prettier, and Jest or Vitest tests) and their usage in the README file. [FOXFLOW-1-17](description) 📜
- Provide detailed instructions for setting up and running the project locally, ensuring newcomers and contributors can quickly get started. [FOXFLOW-1-18](description) 🚀

### Useful Links and Resources 🔗

1. [Angular - Getting started](https://angular.io/guide/quickstart) 🅰️
2. [TypeScript - Getting started](https://www.typescriptlang.org/docs/handbook/typescript-tooling-in-5-minutes.html) 📏
3. [Angular Material UI component library](https://material.angular.io/components/categories)
4. [My favorite Angular Setup in 2025](https://dev.to/this-is-angular/my-favorite-angular-setup-in-2025-3mbo) by Rainer Hahnekamp.