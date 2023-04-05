## Back-end
The back-end code for the registration page is written in Node.js using the Express.js framework. The code is split into two parts: the routing code and the database code.

## Dependencies
The following packages are used in this code:

* express: A web framework for Node.js
* express-validator: A middleware for validating form data in Express.js
* bcrypt: A package for hashing passwords
* authenticate: A custom module for checking if the user is authenticated
* database: A custom module for connecting to the database

## Routing
The routing code handles all the HTTP requests to the '/registration' route. There are two routes defined: a GET route and a POST route.

`GET`

It uses the router object from the express module to define a route for handling HTTP GET requests to the root path (/) of the application. The auth.checkNotAuthenticated middleware function is used to check if the user is already authenticated, and if so, redirect them to a different page. Finally, the function passed as the third argument to the router.get() method uses the res.render() method to render the registration.ejs view and pass any validation errors stored in the validationErrors variable to the view.

`POST`

The POST route is used to handle the form submission from the registration page. It first validates the form data using the check() method from the express-validator middleware. If there are validation errors, it adds them to the flash session and redirects back to the registration page to display the errors.

If the form data passes validation, it hashes the password using the bcrypt package and then creates a new user in the database using the create() method from the custom database module. If the user is successfully created, it creates a new UserRole object and connects it to the newly created User object in the database. Finally, it redirects the user to the login page.

## Front-end

The front-end code for the registration page is written in HTML and uses the Bootstrap CSS framework. The registration page is an EJS template that is rendered on the server side.

### Dependencies
The following packages are used in this code:

bootstrap: A CSS framework for styling web pages

### HTML & CSS
The HTML code for the registration page is split into two parts: the header and the body. The header includes the meta tags, the Bootstrap CSS link, and the title. The body contains the registration form.

The registration form includes input fields for the user's first name, last name, email, password, and confirm password. It also includes a submit button.

If there are any validation errors or server-side errors, they are displayed above the form in an alert box.
CSS

The CSS for the registration page is included in a separate CSS file located in the public/css/ directory. It is used to style the form and add a gradient background.

