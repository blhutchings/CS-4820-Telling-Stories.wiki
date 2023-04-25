This application comes with a choice for how a user's content is stored. The first is the local file system. This setting saves the content locally to the server instance and is only available on that server instance. This causes the application to be scaled horizontally as a user's content data is stored in MySQL and does not know where the content is located. So it is only recommended for single instances, but the easiest.
The other option is using a centralized storage option using MongoDB and an S3 compatible solution (A free and open-source alternative is [MinIO](https://min.io/)). With this solution, MongoDB is used for general h5p form data, and the bucket is used for the binaries.

Most of the implementation can be found in the ```createH5PEditor.js``` file as the H5PEditior is the object that handles anything related to H5P management.

## Local File System
The local file system is the default and requires no additional setup.

[[https://github.com/blhutchings/CS-4820-Telling-Stories/blob/main/images/LocalContentStorage.png]]  

## MongoDB & S3 Compatible  
This alternative is very easy to set up; the hardest part will be the extra infrastructure required.
Provide the required environment variables, and the app will handle the rest. All the required classes will operate just like normal just using remote storage instead. This happens because of the extensive usage of if statements and runtime polymorphism in the H5P Editor.

Required environment variables with examples
```
CONTENTSTORAGE=mongos3
AWS_ACCESS_KEY_ID=minioaccesskey
AWS_SECRET_ACCESS_KEY=miniosecret
AWS_S3_ENDPOINT=http://localhost:9000
AWS_S3_MAX_FILE_LENGTH=100
CONTENT_AWS_S3_BUCKET=testbucket1
TEMPORARYSTORAGE=s3
TEMPORARY_AWS_S3_BUCKET=tempbucket1
MONGODB_URL=mongodb://localhost:27017
MONGODB_DB=testdb1
MONGODB_USER=root
MONGODB_PASSWORD=h5pnodejs
CONTENT_MONGO_COLLECTION=h5p
```
[[https://github.com/blhutchings/CS-4820-Telling-Stories/blob/main/images/RemoteContentStorage.png]]  

