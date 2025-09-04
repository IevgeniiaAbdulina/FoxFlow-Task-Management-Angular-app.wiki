## Criteria for Header.

1. - [ ] FOXFLOW-2-03: Create Header. 

Navigation to login and registration pages for unauthorized users.
Ability to access the main page for all users.

#### Template: 

- Use Angular CLI to generate a new component for the header.
- Add Logo: 
  - Include the FoxFlow logo on the left side of the header.
- Create Link-Buttons:
  - Login Button: Link to the login page.
  - Registration Button: Link to the registration page.
- Language Change Icon-Button:
  - Add an icon button for changing the application language (e.g., a globe icon).
  - Implement a dropdown or modal to select different languages.
- Theme switch (dark/light) Icon-toggle:
  - Add an icon button for changing the application theme (e.g., a Light Mode & Dark Mode).

#### Functionality:

- Centralized Navigation:
  - Add links to all the functional pages of the application on the main page.
  - Each link should redirect the user correctly to the corresponding page.
  - No error occurs during the redirection process.
  - The correct page content is displayed after the redirection.
-  Routing Implementation:
  - Implement routing for navigation between login, registration, and main pages.
  - Implement a 404 (Not Found) page for invalid route requests.

#### Visual Implementation Ideas:

- Consider using descriptive labels for the links to help users understand where each link will take them. For instance, "Login" for the login page and "Register" for the registration page. 💬 [Angular Material Tooltip](https://material.angular.dev/components/tooltip/overview)

#### Styling:

- Use SCSS or [Angular Material](https://material.angular.dev/components/categories) to style the header for a clean and modern look.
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
