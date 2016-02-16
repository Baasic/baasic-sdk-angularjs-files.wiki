# baasicMediaVaultRouteService

Baasic Media Vault Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Media Vault Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicMediaVaultRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicFilesRouteService.parse(
	'<route>/{?embed,fields,options}'
).expand(
	{embed: '<embedded-resource>'}
);
```


### baasicMediaVaultRouteService.find() 

Parses find route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing media vault properties using the phrase or BQL (Baasic Query Language) search.- `page` - A value used to set the page number, i.e. to retrieve certain media vault subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the media vault property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicMediaVaultRouteService.find.expand({searchQuery: '<search-phrase>'});               
```


### baasicMediaVaultRouteService.get() 

Parses get route; this route should be expanded with the Id of the media vault resource.


**Example**:
```js
baasicMediaVaultRouteService.get.expand({id: '<id>'});               
```


### baasicMediaVaultRouteService.streams.get() 

Parses get route; this route should be expanded with the id or path of the desired file stream. Additional supported items are:- `width` - width of the desired derivated image.- `height` - height of the desired derivated image.


**Example**:
```js
baasicMediaVaultRouteService.streams.get.expand({id: '<path>'});               
```


### baasicMediaVaultRouteService.streams.create() 

Parses create route; this route should be expanded with the path which indicates where the stream will be saved.


**Example**:
```js
baasicMediaVaultRouteService.streams.create.expand({path: '<path>'});               
```


### baasicMediaVaultRouteService.streams.update() 

Parses create route; this route should be expanded with the id or path of the previously saved resource. Additional supported items are:- `width` - width of the desired derivated image.- `height` - height of the desired derivated image.


**Example**:
```js
baasicMediaVaultRouteService.streams.update.expand({id: '<path>'});               
```


### baasicMediaVaultRouteService.batch.remove() 

Parses remove route; this URI template can be exanded with the following items:- `width` - width of the desired derivated image.- `height` - height of the desired derivated image.


**Example**:
```js
baasicMediaVaultRouteService.batch.remove.expand({});              
```


### baasicMediaVaultRouteService.batch.update() 

Parses update route; this URI template does not expose any additional options.


**Example**:
```js
baasicMediaVaultRouteService.batch.update.expand({});              
```


### baasicMediaVaultRouteService.settings.get() 

Parses get route; this route doesn not expose any additional options.


**Example**:
```js
baasicMediaVaultRouteService.settings.get.expand({});               
```


### baasicMediaVaultRouteService.settings.update() 

Parses update route; this URI template does not expose any additional options.


**Example**:
```js
baasicMediaVaultRouteService.settings.update.expand({});              
```


### baasicMediaVaultRouteService.processingProviderSettings.find() 

Parses find route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing media vault processing provider setting properties using the phrase or BQL (Baasic Query Language) search.- `page` - A value used to set the page number, i.e. to retrieve certain media vault processing provider settings subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the media vault property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicMediaVaultRouteService.processingProviderSettings.find.expand({searchQuery: '<search-phrase>'});               
```


### baasicMediaVaultRouteService.processingProviderSettings.get() 

Parses get route; this route should be expanded with the Id of the media vault processing provider setting resource.


**Example**:
```js
baasicMediaVaultRouteService.processingProviderSettings.get.expand({id: '<id>'});               
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

