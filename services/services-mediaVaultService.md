# baasicMediaVaultService

Baasic Media Vault Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Media Vault Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicMediaVaultService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of media vault resources matching the given criteria.


**Example**:
```js
baasicMediaVaultService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : '<field>',
  orderDirection : '<asc|desc>',
  search : '<search-phrase>'
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicMediaVaultService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the media vault resource.


**Example**:
```js
baasicMediaVaultService.get('<id>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicMediaVaultService.remove() 

Returns a promise that is resolved once the remove action has been performed. This action will remove a media vault resource from the system if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicMediaVaultRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(mediaVaultEntry);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// mediaVaultEntry is a resource previously fetched using get action.				 
baasicMediaVaultService.remove(mediaVaultEntry)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicMediaVaultService.update() 

Returns a promise that is resolved once the update media vault action has been performed; this action updates a media vault resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicMediaVaultRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(mediaVaultEntry);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// mediaVaultEntry is a resource previously fetched using get action.
mediaVaultEntry.description = '<description>';
baasicMediaVaultService.update(mediaVaultEntry)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicMediaVaultService.streams.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the file stream resource.


**Example**:
```js
baasicMediaVaultService.stream.get('<path>')
.success(function (data) {
    // perform success action here
})
.error(function (response, status, headers, config) {
    // perform error handling here
});
```


### baasicMediaVaultService.streams.getBlob() 

Returns a promise that is resolved once the get action has been performed. Success response returns the file stream resource as a blob.


**Example**:
```js
baasicMediaVaultService.stream.getBlob('<path>')
.success(function (data) {
    // perform success action here
})
.error(function (response, status, headers, config) {
    // perform error handling here
});
```


### baasicMediaVaultService.streams.update() 

Returns a promise that is resolved once the update file stream action has been performed; this action will replace the existing stream with a new one.


**Example**:
```js
baasicMediaVaultService.streams.update('<path>', <file-stream>)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicMediaVaultService.streams.create() 

Returns a promise that is resolved once the create file stream action has been performed; this action will upload the specified file stream.


**Example**:
```js
baasicMediaVaultService.streams.update('<path>', <file-stream>)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicMediaVaultService.batch.remove() 

Returns a promise that is resolved once the remove action has been performed. This action will remove media vault stream resources from the system if successfully completed.


**Example**:
```js
baasicMediaVaultService.batch.remove(<mediaVaultIds>)
  .success(function (data) {
    // perform success action here
  })
  .error(function (response, status, headers, config) {
    // perform error handling here
  });		
```


### baasicMediaVaultService.batch.update() 

Returns a promise that is resolved once the update action has been performed; this action updates specified media vault resources.


**Example**:
```js
baasicMediaVaultService.batch.update(files)
  .success(function (data) {
    // perform success action here
  })
  .error(function (response, status, headers, config) {
    // perform error handling here
  });
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

