It is noted in other wiki pages that we have a MongoEngine class for each collection in the database. We've made some modifications as to how these classes work, how they are inherited, and what features come with each. You'll find all of this in `crits/core/crits_mongoengine.py`.

## CritsQuerySet

The first thing to understand is the custom QuerySet. The QuerySet is the object that is returned to you when you query the database for documents. Our CritsQuerySet has some extra functionality:

* In the Control Panel we allow you to switch between cached and non-cached QuerySets based on your needs. CritsQuerySet supports both instead of just one.
    * Cached QuerySets will automatically read the results of the query into memory and store it in the QuerySet so if you need to loop over the QuerySet more than once it will have a performance benefit. This is good for systems with large amounts of memory.
    * Non-Cached QuerySets will read the results when the QuerySet is accessed. This is good for systems with low amounts of memory, but has a performance hit when looping over the QuerySet more than once.
* The `.only()` method, which normally allows you limit the fields in the results you get, has been changed to always return the `schema_version`. This helps us with auto-migrations (more on that later).
* You can convert the entire contents of a CritsQuerySet using `.to_json()`, `.to_dict()`, `.to_yaml()`, and `.to_csv()`.
* You can sanitize the source list of every document in the CritsQuerySet using `.sanitize_sources()`. This requires a username so it knows which sources to keep.

## CritsDocumentFormatter()

This class can be inherited by a MongoEngine class to give it the following capabilities:

* `.to_json()`
* `.to_dict()`
* `__str__` for easy printing during debugging
* `.merge()` which allows you to take a python dictionary and merge it into the class (fields must match attributes).

This is usually inherited by every top-level object and most Embedded document classes.

## CritsBaseDocument

This class adds the `created` and `modified` attributes to a MongoEngine class. Usually required for top-level objects, rarely if ever used for Embedded Documents.

## CritsSchemaDocument

This class adds a `schema_version` attribute to your class. Almost every major MongoEngine class inherits this. We use schema_version as a way to track what the data in the database looks like. It allows us to determine whether or not we should attempt to migrate the data to the latest version. It also allows us to determine whether or not the data being written to the database is new or existing during some edge-case processing.

## UnsupportedAttrs

This is a very unique class. It's not something to be inherited, but it is a MongoEngine Dynamic Embedded Document. In essence it does absolutely nothing. However, we use this to place any data that was added to a class which is not a currently supported attribute. For example, if you have a 3rd party process that adds Emails to CRITs and it adds a field CRITs doesn't support, your code might look like this:

```python
e = Email()
e.my_unsupported_attribute = "foo"
```

Instead of raising an exception because `my_unsupported_attribute` is not an attribute of the Email class, we instead automatically move that attribute to `unsupported_attrs`. Your object now has this:

```python
e.unsupported_attrs.to_json()
{"my_unsupported_attribute": "foo"}
```

If you write that document to the database, it will retain that information as well. This is a great way for you to add data (whether through code or directly into the database) without CRITs code stomping on it. Eventually if we do wind up supporting that attribute, you can write a quick migration function for the Email class that will move the data from `unsupported_attrs` to the newly supported attribute.

This is also sometimes used when we do our own migrations. If we deprecate or rename an attribute, we'll normally bump the schema_version. By doing so the document will be migrated on access, and we can pull the data out of `unsupported_attrs` into the new attribute. More about how this actually happens later one.

## CritsDocument

One of two major classes to inherit from. Some of the major methods you'll want to understand are:

* **meta**:
    * "duplicate_attrs": If you attempt to run `.merge()` and you don't set "overwrite" to True, then any fields in the dictionary that match an existing attribute which already has data in it, we'll put your data here. You can then review `class._meta['duplicate_attrs']` and deal with the conflicts manually.
    * "migrated": A boolean we set so we know if the document was migrated before it was given to us.
    * "needs_migration": A boolean that is set when we access the document that triggers an auto-migration.
    * "queryset_class": In the event we create multiple QuerySet classes in the future, this will tell us which one it came from.

* **__init__**:
    * We override the `.save()` method from MongoEngine with our own `_custom_save()` function.
    * We override the `.delete()` method from MongoEngine with our own `_custom_delete()` function.
    * It is important to point out that most issues when upgrading to newer versions of MongoEngine stem from our custom functions not having the proper arguments since we ultimately call super() and the data does flow through the normal MongoEngine methods.

* **_custom_save()**:
    * Check that this class has a valid schema_version to save to the database.
    * If it has a `modified` attribute, automatically set it to `datetime.datetime.now()` so we don't have to do this manually across the entire code base.
    * Generate an audit entry for this change.
        * If there is no username passed in to `.save()` then we won't audit the entry since there is no one to attribute the changes to. This can be abused when scripting large sets of changes to prevent the audit log collection from blowing up.

* **_custom_delete()**:
    * Generate an audit entry.
        * If there is no username passed in to `.delete()` then we won't audit the entry since there is no one to attribute the removal to. This can be abused when scripting large sets of removal to prevent the audit log collection from blowing up.
    * Check if this has any relationships to other top-level objects, and remove them so we don't have dangling relationships.
    * Look for any comments made about this top-level object and remove them.
    * Look for any objects that were added for this top-level object and remove them.
        * Some objects are file uploads, so this will remove the files from GridFS.
    * If any users had this as a Favorite, remove it from their profiles.
    * If there is a file in GridFS associated with this top-level object, remove it.
    * If there were buckets associated with this top-level object, update the counts in the global Bucket List.

* **__setattr__**:
    * Determine if this is an unsupported attribute. If it is, then add it to the `.unsupported_attrs` attribute instead.

* **_has_method()**:
    * Helper function so we can quickly determine what methods are available to us in a targeted fashion.

* **_from_son()**:
    * This is the function that converts the SON object we get from the driver into the data in our object.
    * If there are fields in the database that are no longer supported attributes, this will add them to the `.unsupported_attrs` attribute so if you run `.save()` it will remove the field and store the data in its new home.
    * Check the schema_version coming out of the database. If it is `0` then we raise an Exception so we don't end up in an infinite migration loop.
    * If the schema_version coming out of the database is less than the `latest_schema_version` of the class that manages that data, then we will attempt to run through our migration functions to bump it.

* **migrate()**:
    * This should be overridden by each class that inherits from this class.
    * For each top-level object you'll see a `migrate.py` file. It has one main function to attempt a migration, and then one function to migrate from one schema_version to the next. The code should basically drop through each function until it finds the one necessary to do the first migration, and then walk back up the stack to get migrated.
    * This migrate function, when overridden, should call the main migration function in the appropriate `migrate.py` file.

## CritsSourceDocument

This should be inherited if you are going to be tracking source information for this object. This adds a `source` attribute to the class. It also adds:

* **add_source()**: Quickly add a source to this object. It will handle any duplication, instance management, etc.
* **edit_source()**: Edit an existing source.
* **remove_source()**: Remove a source or source instance from this object.
* **sanitize_sources()**: Remove any sources that the provided user should not be seeing.
* **get_source_names()**: Helper function to quickly dump the names of all of the sources associated with this top-level object.

## EmbeddedTickets

This adds the ability to track tickets for a top-level object. It adds a `tickets` attribute and the associated functionality to add/edit/delete/get the tickets for this object.

## CritsStatusDocument

This adds the ability to track a status for a top-level object. It adds a `status` attribute and associated functionality to set the status.

## CritsBaseAttributes

The other major class that almost all top-level objects inherit from. It automatically inherits `CritsDocument`, `CritsBaseDocument`, `CritsSchemaDocument`, `CritsStatusDocument`, and `EmbeddedTickets`. It comes with methods to handle:

* add/edit/remove/format Campaigns
* alter the bucket list
* comment management
* add/edit/delete/sort objects
* removal of favorites from user profiles
* add/edit/remove/sort/sanitize relationships
* add/remove/sanitize releasability