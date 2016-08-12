# Services
Below is a list of the services that we need. Service names will now utilise
UperCamelCase if the service returns a object which is to be invoked, or
lowerCamelCase otherwise. Unless otherwise stated, all services are assumed to be
stateless.

Where possible I have tried to utilise the same terminology as the WFLY docs/dmr.

Throughout this page I have defined objects as generic Javascript objects, however 
if we transition to TypeScript then these will be defined via interfaces. 

## Service Building Blocks

### authenticationService
- Stateful
- Handles login/logout
- Return authentication details
- Can be injected into dmrService to retrieve username/password
- Set launch type here

---

### dmrService
- Simply responsible for executing DMR requests via execute(request);
    - e.g. readResourceDescription();
- This should be injected to all services that need to communicate with the server
- We should make use of higher level constructs than XMLHttpRequest, i.e. $resource or $http
- Using $http we can cache GET responses by default (this can be overriden when required)

##### Dependencies
- dmrService

##### Objects
```javascript
var request = {
    address: ['profile', 'clustered', 'host', 'server-one', ...],
    recursive: true/false,
    recursiveDepth: 1, // This and above are the same as CLI
    cache: false; // If true, then previous GET response can be used
}
```
If request is empty or null, then the parent address defaults to '' and all
other options are false or not applicable (recursiveDepth).

##### Methods
```javascript
execute: function(operation, request);
readAttribute: function(attribute, request);
writeAttribute: function(attribute, value, request);
// etc
```

---

### launchType
- Simple service that sets/gets the launch type
    - Domain, Standalone
    - Set launch type during initial login
- Can use this as the basis of which routes to disable

---

## Services common to all launch types

### cacheService
We can use the launchtype service to determine the address of operations.
E.g. In domain a cache address is:
```
/profile=profile-name/subsystem=datagrid-infinispan/cache-container=cache-container/local-cache=memcachedCache/
```

But in standalone it is:
```
/subsystem=datagrid-infinispan/cache-container=local/local-cache=memcachedCache/
```
#### Dependencies
- dmrService
- launchType

#### Object
```javascript
var Cache = {
    name,
    type,
    profile, // String not object reference
    container, // String
    configuration,
    backup,
    transaction
}
```

#### Methods
```javascript
// In standalone profile/container are ignored, hence why args to the right
getAllCaches: function(profile, container);
getAllCachesByType: function(type, profile, container);
getCache: function(name, type, profile, container);
createCacheFromTemplate: function(templateName, type, profile, container);
// All cache related operations e.g. clear/flush cache
// With the same args as getCache()
```

---

### cacheConfigurationService
Similar to the existing cache-creation-controller.service.js except this will also
return a configuration object

#### Dependencies
- dmrService
- launchType

#### Methods
```javascript
// In standalone profile/container are ignored, hence why args to the right
getAllTemplates: function(profile, container);
getTemplatesByType: function(type, profile, container);
getTemplate: function(name, type, profile, container);
createConfigurationTemplate: function(name, type, configuration, profile, container);
updateConfigurationTemplate: function(name, type, configuration, profile, container);
removeConfigurationTemplate: function(name, type, profile, container);
```

---

### serverService

#### Dependencies
- dmrService
- launchType

#### Objects
```javascript
var Server = {
    name,
    inetAddress,
    coordinator, // all variables below undefined if standalone
    host,
    group
}
```

#### Methods
```javascript
// In standalone name/host are ignored, hence why args to the right
getServer: function(name, host);
getInetAddress: function(name, host);

// Below only available in domain mode
createServer: function(name, host, serverGroup, socketBindingGroup, portOffset, autostart);
startServer: function(name, host, blocking);
```

---

### eventsService

##### Dependencies
- dmrService
- launchtype
- jgroupsService
- containerService

Note, that we depend on jgroupsService even though this is irrelevant in standalone mode.
This is not a problem, as we will check the launchtype and simply ignore this if
the type is STANDALONE.

##### Methods
```javascript
fetchEvents: function(cacheContainer, host, server);
fetchEventsAllClusters: function(); // Use containerService.getAllContainers
```

---


## Domain Services
### containerService
- Used by clusters-view.controller

##### Dependencies
- dmrService
- endpointService
- cacheService

##### Objects
```javascript
var CacheContainer = {
    name,
    profile, // String not object reference
    serverGroup,
    availability,
    caches, // Array of Cache objects
    endpoints, // Array of Endpoint objects
    members, // Array of host names
    sites
};
```
##### Methods
```javascript
getAllContainers: function(); // Returns an array of CacheContainer objects
getContainer: function(name, profileName); // Return an instance of CacheContainer
rebalance: function(name);
```

---

### endpointService

#### Dependencies
- dmrService

#### Object
```javascript
var Endpoint = {
    name,
    port,
    encryption
}
```

#### Methods
```javascript
getAllEndpoints: function(socketBindingGroup);
getEndpoint: function(socketBindingGroup, name);
```

---

### jgroupsService
#### Dependencies
- dmrService

#### Methods
```javascript
getChannelName(profile);
getDefaultStack(host, server);
getServerGroupCoordinator(host, server, channelName);
```
