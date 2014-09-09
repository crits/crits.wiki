**This page is no longer up-to-date and will be updated with the latest changes to Services soon!**

## Developing a New Service

A service is implemented as a Python class that derives from the class `crits.services.core.Service`. The class MUST define the following class-level variables:
* a string variable `name` (which SHOULD be lower_case_and_underscores).
* a string variable `version` that can be parsed into a [`distutils.version.StrictVersion`](http://epydoc.sourceforge.net/stdlib/distutils.version.StrictVersion-class.html). See below for more details on service versions.
* a string variable `type_`, which SHOULD be a value from `Service.TYPE_*`.

A service MUST also define a function with the following with the signature `_scan(self, data)`.

Thus, the most basic service would be the following:

    from crits.services.core import Service
    class DummyService(Service):
        name = "dummy"
        version = "1.0.0"
        type_  = Service.TYPE_CUSTOM

        def _scan(self, context):
            pass


### The `_scan` function

The main work of a service should be performed in the `_scan` function. While this function *can* theoretically do anything, in practice it should be limited to calling other code defined within the service, along with the following functions of the base `Service` class (to be explained later):
* Logging functions: `_debug(msg)`, `_info(msg)`, `_warning(msg)`, `_error(msg)`, `_critical(msg)`
* `_add_result()`
* `_add_file()`
* `_notify()`

Notably, the `_scan` function should not interact directly with Django, MongoDB, or any other components of CRITs.

#### Logging

The logging functions do not currently interact with Python's `logging` module, but instead store messages with the analysis results in the database. There are plans to further integrate the two, but if services want to log to the main `crits.log` file, they can use standard Python logging to do so (see other services for examples). Also, even though messages can be assigned to different log levels, there is no way to adjust the default logging level, so all messages will always be saved.

#### `_add_result`

    def _add_result(self, subtype, result, data=None):

This is the most important function for services to call. Each call to `_add_result` will create a row in the Analysis "Results" section. 

* `subtype` is a string categorizing what "type of thing" the result is. This is intentionally loosely defined. There are plans for specialized searches between the same "subtype" across different services, but this has not been implemented yet. Results with the same `subtype` are also grouped when the results are displayed, but see the caveats below.
* `result` is a string describing the result. It is automatically turned into a link and used to pivot to other samples with an identical `result`, so you should avoid making it completely unique (so there are never any matching samples), but also avoid making it completely general (so there are many unrelated matching samples). This can be a delicate balance to walk, but see other services for examples.
* `data` is a dictionary containing additional information about the result. These are rendered as extra columns in the result tables. If one of the values in this dictionary is itself a dictionary, it will be rendered as a subtable (only one level deep), otherwise it will be rendered as a string.

A few caveats:
* Results with the same "subtype" are only grouped if they are added in order. So if you add results of type "a", "b", "a", and "b" (in that order), four tables will be rendered, but if you add them as "a", "a", "b", "b", only two tables will be rendered.
* Results in the same group should all have the same keys defined in the `data` dictionary, in the same order. The key names from the first row in a table are used as column headers, and assumes that each row has the same data items in the same order. (In theory, Python does not enforce the order of keys in a dictionary, but in practice this hasn't been an issue so far). If you have the same `subtype` of result with different `data`, you should either ensure they get rendered in different tables (by putting a result with a different `subtype` between them), or by using different subtypes for those results.
* If you have a 'md5' key in the `data` dictionary, a link will automatically be created to search for that MD5 elsewhere in CRITs.

#### `_add_file`

#### `_notify`

### Optional Parts of Services

#### Configuration Options

#### `valid_for`

A service class MAY define a class-level static function (using the `@staticmethod` decorator) `valid_for(context)` which accepts an `AnalysisContext` and returns either `True` or `False`. This MAY help determine whether a service should be run on a particular target. If a service doesn't define this function, it will be called for all `AnalyisContext`'s.

### Service Versions
From the [`distutils.version.StrictVersion` documentation](http://epydoc.sourceforge.net/stdlib/distutils.version.StrictVersion-class.html):

    A version number consists of two or three dot-separated numeric components, 
    with an optional "pre-release" tag on the end.  The pre-release tag consists 
    of the letter 'a' or 'b' followed by a number.  If the numeric components of
    two version numbers are equal, then one with a pre-release tag will always 
    be deemed earlier (lesser) than one without.

CRITs services should adhere to the `<major>.<minor>.<revision>` numbering method, where:
* different major versions have incompatible output (including removing features).
* newer minor versions within the same major version may have additional features, but not remove previous features.
* newer revisions within the same major and minor versions are bugfixes.

The intention is that any results **within the same major version** can be replaced with results from a newer minor or bugfix version of the same service without explicit action by the user. Individual services (VirusTotal is one that comes to mind) may opt out of this via a method TBD. **Note:** Automated removal of old analysis results is not currently implemented.

Versions of services which are less than 1.0.0 or which use pre-release tags (version ending in 'a' or 'b' plus a number) should NOT be used on CRITs instances in production, though they may be useful during development of a particular service. The pre-release tag can simply be dropped before deploying or disseminating the service into production instances, and development machines will update seamlessly.
