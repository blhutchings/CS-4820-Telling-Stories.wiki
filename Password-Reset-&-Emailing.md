# Overview 
JSON web tokens (JWTs) are used for user authentication and bycrypt is used for password hashing. To initiate the process click on “forgot password” the user will be redirected to the /password/forgot route/endpoint. 

**Warning**= this functionality will not work if the systems administrator does not have a smtp server and email setup. This is an additional step that is not covered within the app. There are various ways to go about this but it is entirely up to you. For some ideas you can either: 
* Setup and maintain your own smtp server
* Cloud based smtp provider ex) sendgrid.com (note: we are not affiliate nor endorse the use of this business, they were found via a simple google search, do you due diligence)
* Use smtp server relays, or look for ‘free’ smtp servers (we used googles/gmails server for our small-scale development) 


# Implementation Details 
## Email 
We are using nodemailer to facilitate the transfer of our emails. This library is fully open source and can be found here: [[https://github.com/nodemailer/nodemailer]]. Our implementation of this library can be found within the /utils/email/sendEmail.js directory. The only code the end user should have to modify with their smtp server information is: 
[[https://github.com/blhutchings/CS-4820-Telling-Stories/blob/develop/images/sendEmailCode.png]] 

## Password Reset 
