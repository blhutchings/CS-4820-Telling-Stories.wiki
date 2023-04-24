# Overview

Our project makes use of Lumie Education's H5P-NodeJs library found here: [GitHub link](https://github.com/Lumieducation/H5P-Nodejs-library). This library is a collection of server and client side packages that we use to help structure our backend server. This library acts as a standalone server that we can query from our web client, the library proceeds to handle the creation of the H5P components and sends back a formatted response that we can then store in our MongoDB database.  

# Implementation Details  
 
The Lumie project provides an example architecture diagram that is relatively unchanged in our final implementation, it can be see below:  

[[https://github.com/blhutchings/CS-4820-Telling-Stories/blob/develop/images/lumie.png]]  
  
As you can see, the parts in blue are the components we implement. A typical flow would be as follows. A user connects to our web client, navigates to the correct Express route/endpoint, requests a certain component which is then sent to and handled by Lumies H5P server. We then handle the permanent storage and retrieval of any H5P components.