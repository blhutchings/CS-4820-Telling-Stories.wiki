# Overview 
JSON web tokens (JWTs) are used for user authentication and bycrypt is used for password hashing. To initiate the process click on: _forgot password_, and the user will be redirected to the "/password/forgot" route/endpoint. 

**Warning:** this functionality will not work if the systems administrator does not have a smtp server and email setup. This is an additional step that is not covered within the app. There are various ways to go about this but it is entirely up to you. For some ideas you can either: 
* Setup and maintain your own smtp server
* Cloud based smtp provider ex) sendgrid.com (note: we are not affiliate nor endorse the use of this business, they were found via a simple google search, do you due diligence)
* Use smtp server relays, or look for ‘free’ smtp servers (we used googles/gmails server for our small-scale development) 


# Implementation Details 
## Email 
We are using nodemailer to facilitate the transfer of our emails. This library is fully open source and can be found here: [[https://github.com/nodemailer/nodemailer]]. Our implementation of this library can be found within the /utils/email/sendEmail.js directory. The only code the end user should have to modify with their smtp server information is: 

[[https://github.com/blhutchings/CS-4820-Telling-Stories/blob/develop/images/sendEmailCode.png]] 

## Password Reset 
```POST /forgot```
 
This code is generating a unique token using the user's email and id along with a secret key to be used for resetting the user's password. It then creates a reset link using the token and the user's id, which is sent to the user's email address along with a success message. Here's a step-by-step breakdown:
* The code first creates a secret key by concatenating a constant JWT_SECRET and the user's password. The JWT_SECRET is a global constant that should be kept secret and known only to the server.
* Next, a payload is created with the user's email and id.
* The jwt.sign() method is called with the payload, secret key, and an expiration time of 15 minutes specified as { expiresIn: '15m' }. This creates a unique token that can be used to verify the user's identity for resetting their password.
* The reset link is then created by concatenating the user's id and token, and resetLink variable is assigned to this URL string.
* A resetEmailPayload object is created with the user's first name and reset link.
* The sendEmail() function is called with the user's email address, a subject line of "Reset Password", the resetEmailPayload object, and a path to an email template.
* Finally, a success message is added to the request flash message and the user is redirected to a password reset page. 
 
```POST /reset/:id/:token``` 

We validate the request body using the validationResult() function from the express-validator library. If there are validation errors, it is adding them to the flash messages using.
If there are no validation errors, it is getting the id and token from the request parameters, and the password and confirmPassword from the request body. It is then finding the user by their id using the db.User.findFirst() function.
If the user is not found, it is logging an error message and returning. Otherwise, it is concatenating the user's password with the JWT secret to create a secret string. It is then verifying the token using jwt.verify() and the secret, and hashing the new password using bcrypt.hash().
Finally, it is updating the user's password in the database using db.User.update(). 

```GET /reset/:id``` 

This code defines a route to handle GET requests to reset a user's password. When a user clicks on the link sent to them via email to reset their password, they are directed to this route. The route extracts the user's id and token from the request parameters and uses them to look up the user in the database.
If the user exists, the function concatenates the user's password with the JWT_SECRET to create a secret used to verify the authenticity of the token. The function then attempts to verify the token using the secret. If the verification is successful, the function renders the resetPassword.ejs view, passing the user's id and token as variables. 





