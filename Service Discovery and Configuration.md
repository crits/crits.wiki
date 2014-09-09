**This page is no longer up-to-date and will be updated with the latest changes to Services soon!**

**To developers of CRITs services**: This page is for developers of the Service API. You are more than welcome to read this, but you're probably looking for the [Service API](https://github.com/crits/crits/wiki/Service-API) page itself.

***

When CRITs starts, the `ServiceManager` will look for all services (any directory containing an `__init__.py` file) within the specified directories (typically, `/data/crits_services`). The directories to look for services can be modified through the `setconfig` management command or through the Conrol Panel in the UI. The `ServiceManager` will compare the `name` and `version` of the service to what is present in the MongoDB `services` collection.

1. If the service `name` and `version` in the database both match what is loaded from disk, no modifications will be made to the collection.
1. If there is a service on disk that is not in the MongoDB database (`name` comparison only), ServiceManager will add a new document to the collection, with the service disabled (by default). It will use the class-level `default_config` variable of the Service to populate the available config options.
1. If there is a service on disk which is newer than the version in the MongoDB collection (with the same name), the ServiceManager will examine the `default_config` of the newer version to see if there are any new configuration options that were not available in the previous version (i.e. not in the current document), and add those; however, it will **not** modify any existing configuration settings. The resulting document should be identical to if the service had not been present (situation #2), but does not override any modifications made to existing settings. Any changes to the meaning of config settings between versions of a service must be clearly noted in the upgrade documentation for the service (because the settings will not be changed). It will also adjust the version of the service stored in the database.
1. If a service is present in the database but is not located on disk (or throws an ImportError for any reason), it will be automatically marked as disabled. This way, configuration will not be lost if the service is later added, or the ImportError is fixed. The service list page will also show "missing" services, with an option for the CRITs administrator to permanently remove the service configuration (but not the results of running that service, at least not here).

Administrators will not be able to add or remove configuration settings from the web GUI, only modify their values. 

When a new Service subclass object instance is created, its instance-level configuration (`self.config`) will be copied from the MongoDB collection. This will requires one database few more database queries, but the same object could be reused for multiple tasks with the same configuration. Eventually, analysts will be able to override particular configuration options on a task-by-task basis.


## Import and Export

## Configuration Setting metadata
The MongoDB database will only hold key/value pairs with configuration settings. The `default_config` variable in each Service class will define several additional properties about each setting:

1. Name - this will become the key.
1. Type - this will determine the type of widget used to render the edit form, and also help with validation. Currently supported types are `boolean`, `integer`, and `string`.
1. Description - a help message displayed to users when editing the configuration. If not specified, the empty string will be used.
1. Default Value - this will be the value stored in the database before the administrator has a chance to edit it, and also if the administrator resets the service's configuration. If not specified, `boolean`s will be True, `integer`s will be 0, and `strings` will be the empty string (`""`).
1. Required - a boolean. For strings, used to disallow the empty string. This is useful for services which require a value (such as VirusTotal API key), but for which no sensible default exists. If not specified, assumed to be False.
1. Private - a boolean, True for configuration settings which should not be stored in analysis results (such as API key). If not specified, assumed to be False (i.e. it should be stored and shared with results)