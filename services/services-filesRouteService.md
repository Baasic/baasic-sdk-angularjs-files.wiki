# baasicFilesRouteService

Baasic Files Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Files Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicFilesRouteService.find() 

Parses find route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing files properties using the phrase or BQL (Baasic Query Language) search.- `page` - A value used to set the page number, i.e. to retrieve certain files subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the files property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicFilesRouteService.find.expand({searchQuery: '<search-phrase>'});               
```


### baasicFilesRouteService.get() 

Parses get route; this route doesn't expose any properties.


**Example**:
```js
baasicFilesRouteService.get.expand({});               
```


### baasicFilesRouteService.streams.get() 

Parses get route; this route should be expanded with the id or path of the desired file stream.


**Example**:
```js
baasicFilesRouteService.streams.get.expand({id: '<path>'});               
```


### baasicFilesRouteService.streams.create() 

Parses create route; this route should be expanded with the path which indicates where the stream will be saved.


**Example**:
```js
baasicFilesRouteService.streams.create.expand({path: '<path>'});               
```


### baasicFilesRouteService.streams.update() 

Parses create route; this route should be expanded with the id or path of the previously saved resource.


**Example**:
```js
baasicFilesRouteService.streams.update.expand({id: '<path>'});               
```


### baasicFilesRouteService.batch.remove() 

Parses remove route; this URI template does not expose any additional options.


**Example**:
```js
baasicFilesRouteService.batch.remove.expand({});              
```


### baasicFilesRouteService.batch.update() 

Parses update route; this URI template does not expose any additional options.


**Example**:
```js
baasicFilesRouteService.batch.update.expand({});              
```


### baasicFilesRouteService.acl.get() 

Parses get acl route; this URI template should be expanded with the Id of the file entry resource.


**Example**:
```js
baasicFilesRouteService.acl.get.expand(
	{id: '<file-entry-id>'}
);
```


### baasicFilesRouteService.acl.update() 

Parses update acl route; this URI template should be expanded with the Id of the file entry resource.


**Example**:
```js
baasicFilesRouteService.acl.update.expand(
	{id: '<file-entry-id>'}
);
```


### baasicFilesRouteService.acl.deleteByUser() 

Parses deleteByUser acl route which can be expanded with additional options. Supported items are:- `id` - Id of the file entry resource.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified user and file entry resource.- `user` - A value which uniquely identifies user for which ACL policy needs to be removed.


**Example**:
```js
baasicFilesRouteService.acl.deleteByUser.expand({
    id: '<file-entry-id>', 
    accessAction: '<access-action>', 
    user: '<username>'
});
```


### baasicFilesRouteService.acl.deleteByRole() 

Parses deleteByUser acl route which can be expanded with additional options. Supported items are:- `id` - Id of the file entry resource.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified role and file entry resource.- `role` - A value which uniquely identifies role for which ACL policy needs to be removed.


**Example**:
```js
baasicFilesRouteService.acl.deleteByRole.expand({
    id: '<file-entry-id>', 
    accessAction: '<access-action>', 
    role: '<role-name>'
});
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

