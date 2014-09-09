**This page is no longer up-to-date and will be updated with the latest changes to Services soon!**

**To developers of CRITs services**: This page is for developers of the Service API. You are more than welcome to read this, but you're probably looking for the [Service API](https://github.com/crits/crits/wiki/Service-API) page itself.

***

When CRITs starts, the `ServiceManager` will look for all services (any directory containing an `__init__.py` file) within the specified directories (typically, `/data/crits_services`). The directories to look for services can be modified through the `setconfig` management command or through the Control Panel in the UI. The `ServiceManager` will compare the `name` and `version` of the service to what is present in the MongoDB `services` collection.

1. If the service `name` and `version` in the database both match what is loaded from disk, no modifications will be made to the collection.
1. If there is a service on disk that is not in the MongoDB database (`name` comparison only), ServiceManager will add a new document to the collection, with the service disabled (by default). The services `get_config` function will be called to get a default configuration.
1. If there is a service on disk which is newer than the version in the MongoDB collection (with the same name), the ServiceManager will use the `get_config` function, passing in the existing configuration.
1. If a service is present in the database but is not located on disk (or throws an ImportError for any reason), it will be automatically marked as disabled.

Administrators will not be able to add or remove configuration settings from the web GUI, only modify their values. 

## Import and Export

## Configuration Setting metadata
Service configurations are represented as opaque dictionaries in the database. Each service is free to store whatever they like. The service core simply acts as a conduit to get the dictionaries out of the database and into the service, and vice-versa.