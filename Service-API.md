**NOTE: This is an updated version applicable only to CRITs 4.x and newer. If you would like a guide on how to convert older services please see [Converting Services](Converting Services)**

## Developing a New Service

A service is implemented as a Python class that derives from the class `crits.services.core.Service`. The class MUST define the following class-level variables:
* a string variable `name`.
* a string variable `version` that can be parsed into a [`distutils.version.StrictVersion`](http://epydoc.sourceforge.net/stdlib/distutils.version.StrictVersion-class.html). See below for more details on service versions.
* a list variable `supported_types` which should contain strings for each TLO the service supports.
* a string variable `description` which contains a short description of the service.

A service MUST also define a function with the following with the signature `run(self, obj, config)`.

Thus, the most basic service would be the following:

    from crits.services.core import Service
    class DummyService(Service):
        name = "dummy"
        version = "1.0.0"
        supported_types  = ['Sample']
        description = "Dummy service to do stuff."

        def run(self, obj, config):
            pass


### The `run` function

The main work of a service should be performed in the `run` function. While this function *can* theoretically do anything, in practice it should be limited to calling other code defined within the service, along with the following functions of the base `Service` class (to be explained later):
* Logging functions: `_debug(msg)`, `_info(msg)`, `_warning(msg)`, `_error(msg)`, `_critical(msg)`
* `_add_result()`
* `_add_file()`
* `_notify()`

Notably, the `run` function should not interact directly with Django, MongoDB, or any other components of CRITs.

#### Logging

The logging functions do not currently interact with Python's `logging` module, but instead store messages with the analysis results in the database. There are plans to further integrate the two, but if services want to log to the main `crits.log` file, they can use standard Python logging to do so (see other services for examples). Also, even though messages can be assigned to different log levels, there is no way to adjust the default logging level, so all messages will always be saved.

#### `_add_result`

    def _add_result(self, subtype, result, data=None):

This is the most important function for services to call. Each call to `_add_result` will create a row in the Analysis "Results" section. 

* `subtype` is a string categorizing what "type of thing" the result is. This is intentionally loosely defined. Results with the same `subtype` are also grouped when the results are displayed, but see the caveats below.
* `result` is a string describing the result. It is automatically turned into a link and used to pivot to other samples with an identical `result`, so you should avoid making it completely unique (so there are never any matching samples), but also avoid making it completely general (so there are many unrelated matching samples). This can be a delicate balance to walk, but see other services for examples.
* `data` is a dictionary containing additional information about the result. These are rendered as extra columns in the result tables. If one of the values in this dictionary is itself a dictionary, it will be rendered as a subtable (only one level deep), otherwise it will be rendered as a string.

A few caveats:
* Results with the same "subtype" are only grouped if they are added in order. So if you add results of type "a", "b", "a", and "b" (in that order), four tables will be rendered, but if you add them as "a", "a", "b", "b", only two tables will be rendered.
* Results in the same group should all have the same keys defined in the `data` dictionary, in the same order. The key names from the first row in a table are used as column headers, and assumes that each row has the same data items in the same order. (In theory, Python does not enforce the order of keys in a dictionary, but in practice this hasn't been an issue so far). If you have the same `subtype` of result with different `data`, you should either ensure they get rendered in different tables (by putting a result with a different `subtype` between them), or by using different subtypes for those results.
* If you have a 'md5' key in the `data` dictionary, a link will automatically be created to search for that MD5 elsewhere in CRITs.

#### Adding files

If your service wants to add new objects to CRITs you can use the appropriate handlers to do so.

#### `_notify`

Normally results are batched up and written at the completion of the `run` function. If your service is going to take a long time to run you can use the `_notify` function to write results which have already been added to the database.

### Optional Parts of Services

#### Configuration Options

Services that require some configuration can do so via a dictionary that gets stored in the database for you. It is recommended to use forms for this so that you get basic validation for free. Let's take a look at an example service which requires some string to be defined in the configuration:

    class myServiceConfigForm(forms.Form):
        error_css_class = 'error'
        required_css_class = 'required'
        my_option = forms.CharField(required=False,
                                    label="My option",
                                    widget=forms.TextInput(),
                                    help_text="Insert your string here.",
                                    initial='')
        def __init__(self, *args, **kwargs):
            super(myServiceConfigForm, self).__init__(*args, **kwargs)

When a service is first registered with the system the `get_config` function is called. If there is no service with that name in the database the function is passed an empty dictionary. If there is a service with that name in the database the configuration is passed in as a dictionary. By defining this function your service has an opportunity to provide a default configuration, or alter the existing one in the database. Here is an example:

    @staticmethod
    def get_config(existing_config):
        config = {}
        fields = forms.myServiceConfigForm().fields
        for name, field in fields.iteritems():
            config[name] = field.initial

        # If there is a config in the database, use values from that.
        if existing_config:
            for key, value in existing_config.iteritems():
                config[key] = value
        return config

Once your service configuration is obtained it must be validated. This is done with the `parse_config` function. If the configuration is invalid you can raise a ServiceConfigError exception.

    @staticmethod
    def parse_config(config):
        my_option = config.get('my_option', '')
        # Must not be an empty string.
        if not my_option:
            raise ServiceConfigError("my_option required.")

If an administrator needs to view the service details you can use the `get_config_details` function to alter the presentation of your configuration. For example, if you store things in your configuration inside a list it may be nice to convert them to a new-line separated string for presentation purposes, or to use the field label as a better name. Here is an example:

    @staticmethod
    def get_config_details(config):
        display_config = {}

        # Rename keys so they render nice.
        fields = forms.myServiceConfigForm().fields
        for name, field in fields.iteritems():
            display_config[field.label] = config[name]

        return display_config

When an administrator goes to edit your service configuration the `generate_config_form` function is called for your service. This function must return the form class (not instantiated) and a string containing the HTML to display. It is recommended that you use `render_to_string` with the `services_config_form.html` template unless you have a custom template you want to use. Here is an example:

    @classmethod                 
    def generate_config_form(self, config):
        html = render_to_string('services_config_form.html',
                                {'name': self.name,
                                 'form': forms.myServiceConfigForm(initial=config),
                                 'config_error': None})
        form = forms.myServiceConfigForm
        return form, html

#### Runtime Options

Services can define run-time only options, in a similar manner to how they can define configuration options. If your service requires no run-time options you can ignore this part. When your service is executed the `generate_runtime_form` function is called. Similar to configuration options, we recommend you use `render_to_string` with the `services_run_form.html` template, but if you have a custom template you can use that too.

    @classmethod
    def generate_runtime_form(self, analyst, config, crits_type, identifier):
        return render_to_string('services_run_form.html',
                                {'name': self.name,
                                 'form': forms.myServiceRunForm(),
                                 'crits_type': crits_type,
                                 'identifier': identifier})

When the form is submitted the `bind_runtime_form` function is called with the submitted data. This gives your service a chance to manipulate the data as necessary. For example, here is an example where the `start` and `end` values are submitted as a list with a single item in them, but we need to convert it to a string.

    @staticmethod
    def bind_runtime_form(analyst, config):
        # The values are submitted as a list for some reason.
        data = {'start': config['start'][0], 'end': config['end'][0]}
        return forms.myServiceRunForm(data)

If your service needs to validate the submitted data further (ie: a path on disk exists, etc) then you can use the `validate_runtime` function. If validation fails you must raise a ServiceConfigError exception. The function takes in two dictionaries. The first dictionary is the submitted run-time config while the second one is the configuration stored in the database. This allows your service a chance to validate runtime options based upon configuration ones. For example, if your service has config option `foo` and if it is True then the run-time options must have option `bar` it would look like this:

    @staticmethod
    def validate_runtime(config, db_config):
        # To run, if foo then bar must be set.
        if db_config['foo'] and 'bar' not in config:
            raise ServiceConfigError("Need bar key to run.")

Sometimes run-time options can be sensitive and should not be saved in the database. You can use the `save_runtime_config` function to remove sensitive run-time options. This function takes one dictionary as an argument, which is the combined configuration and run-time options. It is a copy of the dictionary submitted to your service for execution so removing things from it will not alter the config parameter submitted to the `run` function. For example, if your service requires an API key you would not want to store that. Note that because dictionaries are mutable objects we do not need to return anything.

    @staticmethod
    def save_runtime_config(config):
        del config['api_key']

#### `valid_for`

A service class MAY define a class-level static function (using the `@staticmethod` decorator) `valid_for(obj)`. The object passed to this function will be a CRITs TLO. This function provides a way for services to decline running on a particular object. This is expressed by raising a ServiceConfigError exception. For example, consider the following `valid_for` which makes sure there is a backing binary for this object.

    @staticmethod
    def valid_for(obj):
        if obj.filedata.grid_id == None:
            raise ServiceConfigError("Missing filedata.")