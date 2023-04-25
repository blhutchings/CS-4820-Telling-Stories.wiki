Users.js file defines a set of endpoints for handling requests related to user administration functionalities (CREATE, READ, UPDATE, DELETE) in an Express web application. The file exports an Express router object, which can be used as middleware to handle various HTTP requests. 

## Search
There is 

## Endpoints

`POST /search`
This route searches the database for a the user that matches the specified user.
The body must contain ```emailSearch``` which is used to match

`GET /:`

This route renders a view for displaying a list of users. It requires the user to be authenticated (using the auth.checkAuthenticated middleware) and checks if the authenticated user has an "Admin" role. If the user does not have the "Admin" role, an "unauthorized" view is rendered. If the user has the "Admin" role, the list of users is retrieved from the database (using the db.user.findMany method), and the list is rendered in an ejs view called "users.ejs", along with pagination information (such as the current page and total number of pages).

`POST /:id/delete:`

This route handles the deletion of a user. It expects the user ID to be included in the URL parameter id, and it tries to find the user in the database (using the db.user.findUnique method) based on the ID. If the user is found, it is deleted from the database (using the db.user.delete method), and the user is redirected to the list of users.

`GET /:id/edit:`

This route renders a view for editing a user. It expects the user ID to be included in the URL parameter id, and it tries to find the user in the database (using the db.user.findUnique method) based on the ID. If the user is found, the user information (including the associated role) is rendered in an ejs view called "edit-user.ejs".

`POST /:id/edit:`

This route handles the submission of a user update form. It expects the user ID to be included in the URL parameter id, and it tries to update the user information in the database (using the db.user.update and db.userRole.update methods) based on the form data submitted in the request body. If the update is successful, a success flash message is set (using a flash messaging library not included in the code snippet), and the user is redirected to the list of users. Otherwise, an error flash message is set, and the user is redirected to the list of users.

##

The users.ejs file is an EJS (Embedded JavaScript) view template that defines the HTML structure and presentation logic for rendering the list of users, including pagination, error messages, and forms for deleting and editing users. The view template includes a partial template for rendering a navigation header. The view template uses Bootstrap and Font Awesome for styling and icons. Note that the view template references external CSS and JavaScript files (not included in the code snippet) for further styling and interactivity.
