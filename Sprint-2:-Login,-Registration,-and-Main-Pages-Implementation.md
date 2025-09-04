## Sprint 2: Login and Home Pages Implementation

🔧 Working with the Repository

- Create a new branch for the current sprint `release/login-home` from the previous sprint's branch `develop`.
- Merge all feature branches into the current sprint's branch.
- At the end of the sprint, create a pull request from the current sprint's branch `release/login-home` to the previous sprint's branch `develop`.
- Once the pull request has been reviewed and approved, merge the `release/login-home` branch into the `develop` branch.

### Login & Registration Page Implementation

#### Requirements

#### 🔗 1. Integration with the Authentication Service. [FOXFLOW-2-01](https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/wiki/Authentication-Service)

- Integrate the login & Registration page with a chosen authentication service (Firebase) to handle user authentication.
- Implement error handling for failed authentication attempts, such as incorrect input data, and display user-friendly error messages.

#### 🔄 2. Redirection. [FOXFLOW-2-02](description)

- Redirect users to the application's `main` page upon successful login or registration.
- Redirect users who are already logged in to the main page if they try to access the login or registration page.

> The `main` page will be completed in Sprint-3. The `main` page has projects and dashboards for logged-in users.


### 🖥️ Home Page Enhancements

#### 🎯 Criteria for Header. [FOXFLOW-2-03]()

- Navigation to login and registration pages for unauthorized users.
- Ability to access the `home` page for all users.

#### 🌐 Centralized Navigation. [FOXFLOW-2-04]()

- Add links to all the functional pages of the application on the `home` page.
- Each link should redirect the user correctly to the corresponding page.

#### 🚦 Routing Implementation. [FOXFLOW-2-05]()

- Implement routing for navigation between `login`, `registration`, and `home` pages.
- Implement a 404 (Not Found) page for invalid route requests.

#### 📋 Page content [FOXFLOW-2-06]()

- Short application description.
- links to GitHub profiles of all authors, the year of creation, the RS School logo, and a link to the Angular course. 
   Use accessible images (alt text) and clear links. 
   Logo: https://rs.school/_next/static/media/rss-logo.c19ce1b4.svg Course: https://rs.school/courses/angular

> Home page content, like the About page. Available to unauthorized users.

### 📚 Useful Links and Resources

- [Implement Google Sign-In(OAuth) in your Angular App in under 15 minutes](https://angular.love/implement-google-sign-inoauth-in-your-angular-app-in-under-15-minutes)