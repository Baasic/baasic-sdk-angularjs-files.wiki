# baasicFilesRouteService

Baasic Files Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Files Route Service to obtain needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicFilesRouteService.find() 

Parses find route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing file properties using the phrase search.- `page` - A value used to set the page number, i.e. to retrieve certain file subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the file property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicFilesRouteService.find.expand(
    {searchQuery: '<search-phrase>'}
);               
```


### baasicFilesRouteService.get() 

Parses get route; this route should be expanded with the Id of the file resource.


**Example**:
```js
baasicFilesRouteService.get.expand(
    {id: '<file-id>'}
);               
```


### baasicFilesRouteService.link() 

Parses link route; this URI template does not expose any additional options.


**Example**:
```js
baasicFilesRouteService.link.expand({});              
```


### baasicFilesRouteService.streams.get() 

Parses get route; this route should be expanded with id or path of desired file stream. Additional supported items are:- `width` - width of desired derived image.- `height` - height of desired derived image.


**Example**:
```js
baasicFilesRouteService.streams.get.expand(
    {id: '<path>'}
);               
```


### baasicFilesRouteService.streams.create() 

Parses create route; this route should be expanded with the path which indicates where the stream will be saved.


**Example**:
```js
baasicFilesRouteService.streams.create.expand(
    {path: '<path>'}
);               
```


### baasicFilesRouteService.streams.update() 

Parses update route; this route should be expanded with the id or path of the previously saved resource. Additional supported items are:- `width` - width of derived image to update.- `height` - height of derived image to update.


**Example**:
```js
baasicFilesRouteService.streams.update.expand(
    {id: '<path>'}
);               
```


### baasicFilesRouteService.batch.unlink() 

Parses unlink route; this URI template does not expose any additional options.


**Example**:
```js
baasicFilesRouteService.batch.unlink.expand({});              
```


### baasicFilesRouteService.batch.update() 

Parses update route; this URI template does not expose any additional options.


**Example**:
```js
baasicFilesRouteService.batch.update.expand({});              
```


### baasicFilesRouteService.batch.link() 

Parses update route; this URI template does not expose any additional options.


**Example**:
```js
baasicFilesRouteService.batch.link.expand({});              
```


### baasicFilesRouteService.acl.get() 

Parses get acl route; this URI template should be expanded with the Id of the file resource.


**Example**:
```js
baasicFilesRouteService.acl.get.expand(
	{id: '<file-id>'}
);
```


### baasicFilesRouteService.acl.update() 

Parses update acl route; this URI template should be expanded with the Id of the file resource.


**Example**:
```js
baasicFilesRouteService.acl.update.expand(
	{id: '<file-id>'}
);
```


### baasicFilesRouteService.acl.deleteByUser() 

Parses deleteByUser acl route which can be expanded with additional options. Supported items are:- `id` - File id which uniquely identifies file resource whose security privileges need to be retrieved and updated.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified user and file resource.- `user` - A value which uniquely identifies user for which ACL policy needs to be removed.


**Example**:
```js
baasicFilesRouteService.acl.deleteByUser.expand({
    id: '<file-id>', 
    accessAction: '<access-action>', 
    user: '<username>'
});
```


### baasicFilesRouteService.acl.deleteByRole() 

Parses deleteByUser acl route which can be expanded with additional options. Supported items are:- `id` - File id which uniquely identifies file resource whose security privileges need to be retrieved and updated.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified role and file resource.- `role` - A value which uniquely identifies role for which ACL policy needs to be removed.


**Example**:
```js
baasicFilesRouteService.acl.deleteByRole.expand({
    id: '<file-id>', 
    accessAction: '<access-action>', 
    role: '<role-name>'
});
```


### baasicFilesRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicFilesRouteService.parse(
	'<route>/{?embed,fields,options}'
).expand(
	{embed: '<embedded-resource>'}
);
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.







