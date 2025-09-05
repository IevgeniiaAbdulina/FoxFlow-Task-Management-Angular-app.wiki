## Integration with the Authentication Service.

### Issue FOXFLOW-2-01: 

- [ ] Configure OAuth [Firebase Authentication](https://firebase.google.com/docs/auth).
> (one or both options)
  - Google
  - GitHub

- [ ] Integrate the login & Registration page with a chosen authentication service (Firebase) to handle user authentication.
- [ ] Implement error handling for failed authentication and display user-friendly error messages.


#### Template: 

- Use Angular CLI to generate a new component for the `login` page.
- Use Angular CLI to generate a new component for the `signup` page.
- The Header is visible on the pages.

- Add a friendly welcome test:
  - Example: "You’re one click away from less busywork"
  - Example: "Welcome to Asana. To get started, please sign in"

- Create Login Button on the `login` page (one or both options):
  - Add `google-auth-button`: Link to the authorization with the Google account.
  - Add `github-auth-button`: Link to the authorization with the GitHub account.

- Create Signup Button on the `signup` page (one or both options):
  - Add `google-auth-button`: Link to the authorization with the Google account.
  - Add `github-auth-button`: Link to the authorization with the GitHub account.

#### Functionality:

- Handle user authentication.
- Error handling for failed authentication.

#### Visual Implementation Ideas:

- Consider using descriptive labels for the links to help users understand where each link will take them. 
  - For instance, "Continue with Google" for the login page and "Continue with your Google work account" for the registration page. 
  - Or "Sign in with GitHub".
- Add the Google / GitHub icon to the button.

#### Styling:

- Use SCSS or [Angular Material](https://material.angular.dev/components/categories) to style the UI elements for a clean and modern look.
- Ensure proper spacing and alignment of elements.

#### Responsiveness:

- Implement a responsive design that works well on both desktop and mobile.
- Optimize images and assets: Ensure images are responsive and load efficiently on all devices.

> Note: Responsive layout (BreakpointObserver or modern CSS) - 15 pts

#### Accessibility:

- Implement ARIA roles and attributes: Use ARIA roles to enhance screen reader compatibility for navigation and task elements.
- Ensure keyboard navigation: Make sure all interactive elements are accessible via keyboard (e.g., tab navigation).
- Use color contrast guidelines: Ensure text and background colors meet WCAG contrast ratio standards for readability.
- Provide alt text for images: Include descriptive alt text for all images to assist visually impaired users.
- [Angular Material Tooltip](https://material.angular.dev/components/tooltip/overview)
