## Redirection.

- [ ] FOXFLOW-2-02: Redirection.

Redirect users to the application's `home` page upon successful login, allowing them to access the main features and content of the application. The `home` page can contain simple text (e.g., "Home") or any other content to demonstrate that the user is successfully logged in. Ensure that the URL in the address bar is changed to the main page's URL, properly handling navigation and user experience during redirection.

#### URL Change and Redirection Tasks:

- Implement a function or module in your application that handles successful authentication by redirecting users from the login page to the `home` page.
- Update the URL in the address bar to reflect the correct URL for the main page (e.g., "/home") upon successful login and redirection.
- Ensure that the browser's navigation (history) is updated correctly when redirecting users to the main page, allowing them to use the back button to navigate to the previous page if necessary.
- Make sure that the user's authentication state is preserved during the redirection process, allowing them to stay logged in when accessing the `home`  page.

#### Redirection and Authentication State Checking Tasks:

- Implement a function, service, or route guard in your application that checks whether a user is already authenticated when they attempt to visit the login page.
- If the user is authenticated, redirect them to the `home` page, preventing access to the login page while they are logged in.
- Update the URL in the address bar to reflect the correct URL for the `home` page (e.g., "/home") for authenticated users redirected from the login page.
- Ensure that the browser's navigation (history) is updated correctly when redirecting authenticated users to the `home` page.

#### Handle Authentication Token:

- Obtain the authentication token securely after a successful login attempt, allowing for seamless user authentication across the application.