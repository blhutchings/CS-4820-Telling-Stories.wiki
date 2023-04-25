# Overview 

Welcome to the CS-4820-Telling-Stories wiki! 
This app is an extension of the commonly used H5P framework (which can be found at [www.h5p.org](http://www.h5p.org/)). With H5P it's easy to make interactive content! And now, with our app, it's easy to create, edit and manage all of your H5P content. Now, before we hop into the implementation details, we would like to give another heartfelt thanks to the Lumie Education team as their NodeJS-H5P library was an integral part to our application and how we interface with the H5P framework (p.s there is a wiki page dedicated to how we used this library). Their project can be found [here](https://github.com/Lumieducation/H5P-Nodejs-library).  
  

[[https://github.com/blhutchings/CS-4820-Telling-Stories/blob/main/images/homePage.png]]

# Available Features 

* Account creation
* Retention of any h5p components you make
* Intuitive GUI interface that allows you to create, edit and delete H5P components
* Password reset functionality that adheres to modern privacy/security standards
* Admin account
* Admin functionality (maintain site by adding/removing users and/or content)

# Tech Stack
This application makes use of: 
* Node.js 
* SQL
* Express.js
* EJS Templating language
* Jest and Cypress for testing
* Prisma for our ORM language
* And finally, numerous javascript packages created by various developers all over the world!

# How to Deploy Our App

## Requirements... 
Our application makes use of various technologies. For an end user to successfully deploy it you will need:
* Node.js and npm 
* SMTP server and associated email to handle all outgoing emails
* SQL database that you manage/have executive control over

***

1) Clone our repo: 
```Git clone https://github.com/blhutchings/CS-4820-Telling-Stories.git``` 

2) Install various dependencies via: ```npm install``` 

**NOTE:** If on Windows, you must use Git Bash for ```npm install``` to work as planed.
Otherwise, the H5P download script will fail.

3) Creation of .env file with the following variables is mandatory.
``` 
JWT_SECRET=
SESSION_SECRET=
DATABASE_URL=
DOMAIN=
EMAIL=
EMAIL_PASSWORD=
``` 
4) And finally.. **Launch the app!**
```npm run start``` 









