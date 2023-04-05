JavaScript file for handling the routes of the H5P (HTML5 Package) editor and player in an Express application. It provides endpoints for creating, editing, playing, and deleting H5P content.

## Endpoints

### GET ${h5pEditor.config.playUrl}/:contentId: 
This endpoint renders the completed H5P component with the provided contentId parameter. It uses the h5pPlayer module to render the H5P page, passing in the contentId, req.user (user object), languageOverride (optional language override, default is 'auto'), and other rendering options. The rendered H5P page is sent as a response to the client with a 200 status code.

### GET /edit/:contentId: 
This endpoint renders the H5P editor page for the content with the provided contentId parameter. It uses the h5pEditor module to render the editor page, passing in the contentId, languageOverride, and req.user (user object). The rendered editor page is sent as a response to the client with a 200 status code.

### POST /edit/:contentId: 
This endpoint saves or updates the H5P content with the provided contentId parameter. It expects the content data in the request body as req.body.params.params, req.body.params.metadata, req.body.library, and req.user. It uses the h5pEditor module to save or update the content and returns the contentId of the saved or updated content as a JSON response to the client with a 200 status code.

### GET /new: 
This endpoint renders the H5P editor page for creating new content. It uses the h5pEditor module to render the editor page with no contentId, passing in the languageOverride and req.user. The rendered editor page is sent as a response to the client with a 200 status code.

### POST /new: 
This endpoint creates new H5P content. It expects the content data in the request body as req.body.params.params, req.body.params.metadata, req.body.library, and req.user. It uses the h5pEditor module to create the content and returns the contentId of the created content as a JSON response to the client with a 200 status code.

### GET /delete/:contentId: 
This endpoint deletes the H5P content with the provided contentId parameter. It uses the h5pEditor module to delete the content and returns a success message as a response to the client with a 200 status code. If an error occurs while deleting the content, an error message is sent with a 500 status code.

# H5P CONTENT ROUTE
This function is used to handle HTTP requests related to rendering H5P content metadata using the provided editor object. It is intended to be used as a middleware function in an Express application.

###  Parameters:
editor (object): An instance of the H5P editor object from the @lumieducation/h5p-server package.

### Functionality:
Retrieves a list of content IDs using the editor.contentManager.listContent() method.
Fetches metadata for each content ID using the editor.contentManager.getContentMetadata() method, passing in the content ID and the req.user object for authentication.
Maps the fetched metadata to an array of content objects with properties content (metadata) and id (content ID).
Sends the array of content objects as a JSON response to the client using res.json().

### Response:
Status 200: The array of content objects is sent as the response body, and the response is terminated with res.end().
Status 500: If an error occurs during the retrieval or mapping of content metadata, an error message is sent as the response body, and the response is terminated with res.end().

### Error Handling

If any error occurs while processing the requests, an error message is sent as a response to the client with an appropriate status code. The error messages include details about the error, such as the error message and the affected content ID.
