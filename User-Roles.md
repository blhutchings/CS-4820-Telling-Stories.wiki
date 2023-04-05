# Overview 
Our application supports the use of various user roles (regular, and admin) which dictates what actions they are able to perform across the site. For example, admins are given extra power to either add or remove other users.

# Implementation Details 
```GET /user``` 
 
The handler function first checks whether the user making the request is authenticated using the auth.checkAuthenticated middleware. If the user is not authenticated, they are redirected to a login page. If the user is authenticated and has the role of "Admin", the handler retrieves a list of users from the database using the db.user.findMany() method. It calculates the number of users in the database and the total number of pages needed to display all the users based on a predetermined page size. If the user is not an admin, the handler renders an "unauthorized" page. The handler then renders a "users" page and passes it the retrieved list of users, the current page number, and the total number of pages. It also passes the name of the authenticated user to be displayed on the page. If there is an error in the execution of the handler function, the server responds with a 500 status code and an "Internal server error" message. 

```POST /user/:id/delete``` 
 
This code defines a POST route for deleting a user from the database. When a user sends a POST request to this route with the user ID as a parameter, the server finds the user by ID, deletes it from the database using Prisma's delete() method, and then redirects the user to the list of remaining users. 

```GET /user/:id/edit``` 
 
This endpoint handles requests to /users/:id/edit where :id is a parameter that represents the ID of the user to edit. When a GET request is received, it first extracts the user ID from the request parameters and tries to find the user in the database using the db.user.findUnique method. If the user is not found, it sends a 404 status code and error message to the client. If the user is found, it renders an edit-user view. The edit-user view is responsible for displaying the user data in a form that can be edited by the user. 

```POST /user/:id/edit``` 
 
This code defines a route for updating a user's information. When the route is triggered with a POST request, it extracts the user's updated information (first name, last name, email, and role) from the request body, as well as the user's ID from the URL parameters. Then, it attempts to update the user's information and role in the database using the user's ID as the key. If the update fails, it sets an error flash message and redirects the user back to the form to try again. **Note **that this code assumes the existence of a database schema with tables for "user" and "userRole".