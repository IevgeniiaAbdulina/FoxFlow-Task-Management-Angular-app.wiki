## Sprint 2: Login and Main Pages Implementation

🔧 Working with the Repository

- Create a new branch for the current sprint `release/login-main` from the previous sprint's branch `develop`.
- Merge all feature branches into the current sprint's branch.
- At the end of the sprint, create a pull request from the current sprint's branch `release/login-main` to the previous sprint's branch `develop`.
- Once the pull request has been reviewed and approved, merge the `release/login-main` branch into the `develop` branch.

### Login & Registration Page Implementation

#### Requirements

#### 🔗 1. Integration with the Authentication Service. [FOXFLOW-2-01](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Authentication-Service)

- Integrate the login & Registration page with a chosen authentication service (Firebase) to handle user authentication.
- Implement error handling for failed authentication attempts, such as incorrect input data, and display user-friendly error messages.

#### 🔄 2. Redirection. [FOXFLOW-2-02](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Login-Redirection)

- Redirect users to the application's `home` page upon successful login or registration.
- Redirect users who are already logged in to the `home` page if they try to access the `login` or `registration` page.

> The task of creating a "home" page is below. The `home` page has projects and dashboards for logged-in users.


### 🖥️ Main Page Enhancements

#### Requirements

#### 🎯 1. Criteria for Header. [FOXFLOW-2-03](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Header)

- Navigation to login and registration pages for unauthorized users.
- Ability to access the `main` page for all users.

#### 🌐2.  Centralized Navigation. [FOXFLOW-2-04]()

- Add links to all the functional pages of the application on the `main` page.
- Each link should redirect the user correctly to the corresponding page.

#### 🚦 3. Routing Implementation. [FOXFLOW-2-05]()

- Implement routing for navigation between `login`, `registration`, and `main` pages.
- Implement a 404 (Not Found) page for invalid route requests.

#### 📋 4. Main Page content [FOXFLOW-2-06](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Main-page-Content)

- Short application description.
- links to GitHub profiles of all authors, the year of creation, the RS School logo, and a link to the Angular course. 
   Use accessible images (alt text) and clear links. 
   Logo: https://rs.school/_next/static/media/rss-logo.c19ce1b4.svg Course: https://rs.school/courses/angular

> Main page content, like the About page. Available to unauthorized users.

### 📚 Useful Links and Resources

- [Implement Google Sign-In(OAuth) in your Angular App in under 15 minutes](https://angular.love/implement-google-sign-inoauth-in-your-angular-app-in-under-15-minutes)