## Library Storage with MongoDB

There is an implementation of the `ILibraryStorage` interface that stores the metadata and files of libraries in MongoDB and a S3 like system.
There is another very similar storage class `MongoS3LibraryStorage` which uses S3 to store library files and might be a better fit if you have to storage very large library files (none of the normal content types do!) or if you need to reduce load on your MongoDB server.

You must add it manually to your application using `npm install mongodb`

**Usage**

You must import the storage implementation:

`import { MongoLibraryStorage, initMongo } from '@lumieducation/h5p-mongos3';`

Initialize the storage implementation like this:

```
const { MongoLibraryStorage, initMongo } = require('@lumieduation/h5p-mongos3');
Initialize the storage implementation like this:
const storage = new MongoLibraryStorage(    
    (
        await initMongo(
            'mongodb://127.0.0.1:27017', // optional if env. variable is set
            'testdb1', // optional if env. variable is set
            'root', // optional if env. variable is set
            'h5pnodejs' // optional if env. variable is set
        )
    ).collection('h5p'),    
);
await storage.createIndexes();
```
You will also need to specify this option in the environment variables.
```
LIBRARYSTORAGE=mongos3
```

You can safely call createIndexes() every time you start you application, as MongoDB checks if indexes already exist before it creates new ones.

## Library Storage with Local File Storage
This is the default option for H5P Library Storage if no environment variable is specified.

All library files will be installed locally inside 
`h5p/libraries`