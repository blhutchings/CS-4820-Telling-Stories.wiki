# Overview 


This project utilizes Prisma which is an open-source database toolkit that simplifies database access and management for developers. It provides a type-safe and intuitive way to access databases by generating a type-safe database client from a data model defined using the Prisma schema language. You can read more about it here: [[https://www.prisma.io/]] 
 
# Implementation Details 
Our implementation uses MySQL for the backend, but we don't have to manually create the database via raw SQL commands. We can outline our configuration in our schema.prisma file. We create different models/tables such as USER and USERROLE and then define each table's attributes via fields (such as: id, email, password, firstName etc).  

```generator client{}``` 

In the context of Prisma, a generator is a plugin that generates code based on the Prisma schema. The prisma-client-js provider generates a JavaScript client that can be used to interact with a Prisma database. This client provides a set of methods that can be used to perform CRUD (Create, Read, Update, Delete) operations on the database.
By defining this generator, Prisma will generate a JavaScript client with the same name (client) that can be used in the application to communicate with the Prisma database. 

```datasouce db{}``` 
 
A datasource is a configuration that specifies how to connect to a database. The mysql provider is a database driver that enables communication with a MySQL database.
The url parameter is used to specify the connection URL for the MySQL database, and it is being retrieved from the DATABASE_URL environment variable using the env function. The connection URL typically contains the hostname, port, database name, username, and password needed to connect to the database.
 
```model User{}``` 

Used to store information about each unique user, has the following fields: 
* id Int Serves as the primary key of the User model. It is annotated with @id and @default(autoincrement()) to indicate that it is an auto-incrementing primary key.
* email ```String``` Annotated with @unique to indicate that each email must be unique in the database.
* password ```String``` Store the hashed user's password.
* firstName ```String``` Optional string field to store the user's first name.
* lastName ```String``` Optional string field to store the user's last name.
* createdAt ```DateTime``` Annotated with @default(now()) to indicate that it will automatically set the current date and time as the default value for this field when a new User record is created.
* UserRole ```Relation``` Identifier field of UserRole 
* Content ```Relation``` Identifier field of Content



```model UserRole{}``` 

UserRole represents the relationship between a User and a Role. The UserRole model has three fields: 
* id ```Int``` Serves as the primary key for the model and is set to auto-increment by default.
* role ```String``` Stores the user's role.
* user ```Relation``` Field that links a UserRole record to a User record. This field is annotated with the @relation directive, which specifies the fields used to establish the relation between the two models. In this case, the fields array contains a single element id, which refers to the primary key of the User model. The references array contains the same value [id], indicating that the user field is a foreign key that references the id field of the User model.


```model Role{}``` 
 
Role is an enum that defines two possible values, User and Admin. Enums are often used to represent a fixed set of values that have a clear meaning in the context of an application, such as user roles. We are using it to classify each of our users into either User or Admin (thus dictating what they are able to do on our site). 
* "User"
* "Admin"

```model Content{}```

Content represents the permissions and user attached to a piece of content.

 * @@id([id, userId]) A Composite key to specify the user attached to the content
 * id ```String``` The content Id
 * userId ```Int``` The user's id
 * updatedAt ```DateTime``` Last time content was updated
 * isOwner ```Boolean``` Used to tell if userId attached is the original owner
 * delete ```Boolean``` Whether the user can delete the content
 * download ```Boolean``` Whether the user can download the content
 * edit ```Boolean``` Whether the user can edit the content
 * view ```Boolean``` Whether the user can view the content

