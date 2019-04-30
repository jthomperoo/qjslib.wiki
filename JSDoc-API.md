# Global





* * *

## Class: QRadar


### QRadar.getApplicationId() 

Returns the id of the current application.
<p>
This function can only be used where JavaScript is included using
the page_scripts section of an application manifest.json file.

**Returns**: `Number`, The id of the current application.

### QRadar.getApplicationBaseUrl(id) 

Returns the base URL of an application.
<p>
The format of the returned URL is: https://&lt;ip address&gt;/console/plugins/&lt;app id&gt;/app_proxy
<p>
This function can only be used where JavaScript is included using
the page_scripts section of an application manifest.json file.

**Parameters**

**id**: `Number`, The id of an application to get the base URL for.
                       If not supplied, the id of the current application is used.

**Returns**: `String`, The base URL of an application.

### QRadar.getSelectedRows() 

Returns the ids of selected rows on a list page such as the offense or asset list.

**Returns**: `Array`, The ids of the selected rows.
                 If no rows are selected, the array will be empty.

### QRadar.getItemId() 

Returns the id of the item being viewed (e.g. asset, offense).

**Returns**: `String`, Item id.

### QRadar.rest(args) 

Calls a REST method using an XMLHttpRequest.

**Parameters**

**args**: `Object`, Calls a REST method using an XMLHttpRequest.

 - **args.httpMethod**: `String`, The HTTP method to use (GET/PUT/POST/DELETE).

 - **args.path**: `String`, The path to the REST endpoint.
<ul>
<li> To call a QRadar REST API, path must start with "/api".
<li> To call a REST endpoint in your application, path must start with "/application".
<li> Any other path must be a fully-qualified URL, otherwise the function behaviour is undefined.
</ul>

 - **args.body**: `String`, The data to POST or PUT.

 - **args.onComplete**: `function`, Callback function to be invoked when the REST request finishes.
                                      The function can access the XMLHttpRequest using "this".

 - **args.onError**: `function`, Callback function to be invoked if the REST request fails to complete.

 - **args.headers**: `Array`, Headers to be supplied with the REST request.
                                Each array entry should be a JSON object with "name" and "value" properties.

 - **args.contentType**: `String`, MIME type of a POST or PUT request.
                                                        Default value is used only if Content-Type is not
                                                        supplied in args.headers.

 - **args.timeout**: `Number`, HTTP timeout, in milliseconds, to be supplied with an asynchronous REST request.
                                 If args.async is false, the timeout is ignored.

 - **args.async**: `boolean`, Set to false to make a synchronous request.
                                     WARNING: this is not recommended.


### QRadar.fetch(path, options, timeout) 

Uses the fetch API (or polyfilled alternative) to make a HTTP request, returning a promise.

**Parameters**

**path**: `*`, The path to the endpoint.
<ul>
<li> To call a QRadar REST API, path must start with "/api".
<li> To call a REST endpoint in your application, path must start with "/application".
<li> Any other path must be a fully-qualified URL, otherwise the function behaviour is undefined.
</ul>

**options**: `*`, Fetch options, defining method, headers etc.
See https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#Supplying_request_options
Default values:
headers = Content-Type: application/json
credentials = same-origin

**timeout**: `*`, Timeout in milliseconds, if a timeout occurs throws error
Default: 5000ms (5 seconds)


### QRadar.getCurrentUser() 

Returns information on the currently logged in QRadar user, including their name and role.

**Returns**: `Object`, The currently logged in QRadar user.
                  WARNING this function uses a synchronous JavaScript call.

### QRadar.openOffense(offenseId, openWindow) 

Opens the details page of an offense, either in a new window or in the Offenses tab.

**Parameters**

**offenseId**: `String | Number`, The id of the offense to be viewed.

**openWindow**: `boolean`, If true, open the result in a new window.
                                     Otherwise, open in the Offenses tab.


### QRadar.openAsset(assetId, openWindow) 

Opens the details page of an asset, either in a new window or in the Assets tab.

**Parameters**

**assetId**: `String | Number`, The id of the asset to be viewed.

**openWindow**: `boolean`, If true, open the result in a new window.
                                     Otherwise, open in the Assets tab.


### QRadar.openAssetForIpAddress(ipAddress, openWindow) 

Opens the details page of an asset for an IP address, either in a new window or in the Assets tab.

**Parameters**

**ipAddress**: `String`, The IP address of the asset to be viewed.

**openWindow**: `boolean`, If true, open the result in a new window.
                                     Otherwise, open in the Assets tab.


### QRadar.openEventSearch(aql, openWindow) 

Runs an event search with the specified AQL string, either in a new window or the Event Viewer tab.

**Parameters**

**aql**: `String`, The AQL search string to execute.

**openWindow**: `boolean`, If true, open the search in a new window.
                                     Otherwise, open in the Event Viewer tab.


### QRadar.openFlowSearch(aql, openWindow) 

Runs a flow search with the specified AQL string, either in a new window or the Flow Viewer tab.

**Parameters**

**aql**: `String`, The AQL search string to execute.

**openWindow**: `boolean`, If true, open the search in a new window.
                                     Otherwise, open in the Flow Viewer tab.


### QRadar.getNamedService(services, serviceName, serviceVersion) 

Selects and returns a service from a list retrieved by a /gui_app_framework/named_services
REST API call.

**Parameters**

**services**: `Array`, The array returned by /gui_app_framework/named_services.

**serviceName**: `String`, The name of the service to look for in services.

**serviceVersion**: `String`, The version of the service to look for in services.

**Returns**: `Object`, The service with the given name and version from the services list.

### QRadar.getNamedServiceEndpoint(service, endpointName) 

Selects and returns a service endpoint.

**Parameters**

**service**: `Object`, A service object as returned by QRadar#getNamedService|QRadar.getNamedService.

**endpointName**: `String`, The name of the endpoint to look for in the service object.

**Returns**: `Object`, The service endpoint with the given name.

### QRadar.buildNamedServiceEndpointRestArgs(restArgs, endpoint, parameterValues, bodyValue) 

Populates an arguments object to be used in a QRadar#rest|QRadar.rest call to a named service endpoint.

**Parameters**

**restArgs**: `Object`, A possibly empty object which will be populated with arguments for a
                           call to QRadar#rest|QRadar.rest. The properties of restArgs which can be
                           populated by this function are: httpMethod, path, body and contentType.
                           All other properties must be populated by the caller.

**endpoint**: `Object`, A service endpoint object as returned
                           by QRadar#getNamedServiceEndpoint|QRadar.getNamedServiceEndpoint.

**parameterValues**: `Object`, Contains properties whose values will be used to populate the
                                    endpoint's PATH/QUERY/BODY parameters.

**bodyValue**: `Object`, A complete body value to be supplied with a POST or PUT.

**Returns**: `Object`, restArgs populated with properties from endpoint, parameterValues and bodyValue.

### QRadar.callNamedServiceEndpoint(serviceName, serviceVersion, endpointName, restArgs, parameterValues, bodyValue) 

Makes a REST API call to a named service endpoint.
<p>
This is a wrapper function which calls the /gui_app_framework/named_services REST API,
picks out the specified service endpoint, and invokes it using the supplied parameters/values.

**Parameters**

**serviceName**: `String`, See QRadar#getNamedService|QRadar.getNamedService serviceName.

**serviceVersion**: `String`, See QRadar#getNamedService|QRadar.getNamedService serviceVersion.

**endpointName**: `String`, See QRadar#getNamedServiceEndpoint|QRadar.getNamedServiceEndpoint endpointName.

**restArgs**: `Object`, See QRadar#buildNamedServiceEndpointRestArgs|QRadar.buildNamedServiceEndpointRestArgs restArgs.

**parameterValues**: `Object`, See QRadar#buildNamedServiceEndpointRestArgs|QRadar.buildNamedServiceEndpointRestArgs parameterValues.

**bodyValue**: `Object`, See QRadar#buildNamedServiceEndpointRestArgs|QRadar.buildNamedServiceEndpointRestArgs bodyValue.




* * *










