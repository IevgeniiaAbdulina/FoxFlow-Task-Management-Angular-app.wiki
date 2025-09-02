## Sprint 2: Login and Home Pages Implementation

🔧 Working with the Repository

- Create a new branch for the current sprint `release/login-home` from the previous sprint's branch `develop`.
- Merge all feature branches into the current sprint's branch.
- At the end of the sprint, create a pull request from the current sprint's branch `release/login-home` to the previous sprint's branch `develop`.
- Once the pull request has been reviewed and approved, merge the `release/login-home` branch into the `develop` branch.

### Login & Registration Page Implementation

#### Requirements

#### 🔗 1. Integration with Authentication Service

- Integrate the login & Registration page with a chosen authentication service (Firebase) to handle user authentication. [FOXFLOW-2-01](description)
- Implement error handling for failed authentication attempts, such as incorrect input data, and display user-friendly error messages. [FOXFLOW-2-02](description)

#### 🔄 2. Redirection

- Redirect users to the application's `main` page upon successful login or registration. [FOXFLOW-2-03](description)
- Redirect users who are already logged in to the main page if they try to access the login or registration page. [FOXFLOW-2-04](description)

> The `main` page will be completed in Sprint-3. The `main` page has projects and dashboards for logged-in users.


### 🖥️ Home Page Enhancements

#### 🎯 Criteria for Header

- Navigation to login and registration pages for unauthorized users. [FOXFLOW-2-05]()
- Ability to access the `home` page for all users.  [FOXFLOW-2-06]()

#### 🌐 Centralized Navigation

- Add links to all the functional pages of the application on the `home` page. [FOXFLOW-2-07]()
- Each link should redirect the user correctly to the corresponding page. [FOXFLOW-2-08]()

#### 🚦 Routing Implementation

- Implement routing for navigation between `login`, `registration`, and `home` pages. [FOXFLOW-2-09]()
- Implement a 404 (Not Found) page for invalid route requests. [FOXFLOW-2-10]()

#### 📋 Page content

- Short application description.
- links to GitHub profiles of all authors, the year of creation, the RS School logo, and a link to the Angular course. 
   Use accessible images (alt text) and clear links. 
   Logo: https://rs.school/_next/static/media/rss-logo.c19ce1b4.svg Course: https://rs.school/courses/angular

> Home page content, like the About page. Available to unauthorized users.

### 📚 Useful Links and Resources

- [Implement Google Sign-In(OAuth) in your Angular App in under 15 minutes](https://angular.love/implement-google-sign-inoauth-in-your-angular-app-in-under-15-minutes)