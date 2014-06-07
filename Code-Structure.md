## Core

* **contrib**: A directory of random useful content provided by the community. None of the content here is required for CRITs to run, but can be useful for administrators and command-line users.
* **crits**: The core project. This is where all of the code lives. More information can be found below.
* **documentation**: All of our documentation can be found here. `help_main.html` is what is rendered in the "Help" section of the UI.
    * **src**: Config files for generating Sphinx documentation. You can run `make html` in this directory to generate HTML that you can host to view.
* **extras**: Configuration files to assist administrators in setting up Apache. Also contains a `www` directory. This directory houses all of our JavaScript and CSS. We run `python manage.py collectstatic` for all PRs so it doesn't need to be performed by administrators on their end. The static content that is collected goes in the `www` directory as well.
    * `www/css/jquery-themes` is a place where you can create and add new themes to your install. It requires:
        * `style.css`: A *full* CSS replacement for the entire site. It is best to copy the one from the default theme and modify it from there.
        * `jquery-ui.1.10.3.custom.min.css`: The themeroller CSS file you generated.
        * `images`: The directory of images that came with your themeroller.
* **logs**: A directory where CRITs logs are generated.
* **release_notes**: As releases occur we will create files for them here. They are in the format of "#.#.txt"  (ex: 3.1.txt).
* **AUTHORS**: Major contributors to the project. If you contribute often you might find yourself being asked if you'd like to be added to this file.
* **DEPENDENCIES**: A list of the major dependencies necessary for the project to run.
* **UPDATING**: Developer notes to those tracking branches so they can be aware of major changes, new dependencies, migration requirements, etc. If you submit a PR you might be asked to update this file if you haven't already depending on the type and size of change you are making.

## `crits` directory.

This is where most of the magic happens. Each top level object or major feature has its own directory. This allows us to, as best as possible, keep the code for that top-level object or feature contained in a single space. Historically there has been a lot of bleeding of code across directories to support top-level object integration between each other (ex: Creating Indicators out of Domains, IPs, Objects, etc.).

* **settings.py**: The main configuration file for the project. In general you should never have to modify this file. If you need to override any settings in here you should use either `crits/config/database.py` or `crits/config/overrides.py`, both which are gone over in detail in the README.
* **urls.py**: This file maintains all of the URLs for the project and imports any other URLs files (Services can have their own URLs which is described in the Services section below).
* **service_env.py**: This file creates the service environment when the web server starts.

The common structure for a directory in `crits` is:

* **api.py**: If this feature/top-level object is exposed through the API, this is the file that contains the code to do so. It contains a unique Resource class for that feature. The resource class inherits from our core API resource, and is registered in `crits.urls`.
* **class files**: Each collection in the database is managed by a MongoEngine class. Depending on which feature that collection is for, you will find a class file for that feature in the appropriate place. For example, the `sample` collection has a `Sample` MongoEngine class that lives in `crits/samples/sample.py`. There are other collections like `backdoor_details` which are leveraged only by Samples, so the class file for it is located in `crits/samples/backdoor.py`.
* **forms.py**: If this feature/top-level object needs to expose forms to the user in the UI, the classes for them can be found here.
* **handlers.py**: The bulk of the backend code for doing any work should go here. This allows us to leverage the functions by both the views for web-based interactions, and scripts for command-line interactions, ensuring everything reacts the same way regardless of how you are trying to react to the system.
* **migrate.py**: This file handles migrating schema versions. Whenever a document is read from the database, the class will get populated with the data and the schema_version will be checked. If it doesn't match the latest schema version for that class, it will try to use this file to automatically migrate before code execution continues.
* **views.py**: The code that handles requests/responses for the web interface. The code that goes in here should be as light-weight as possible, always handing as much processing as possible to a handler. In general we say that views should process the request and manipulate the request data to hand off to a handler, and should manipulate the handler's response to send back to the user. Anything more than that should go into a handler.
* **other files**: Any other files you find are usually class files or helper functions to make lives easier.
* **static**: This directory will usually contain a `css` and/or a `js` directory. These files tend to be specific to the features found in this directory. When `python manage.py collectstatic` is run, the files in the static directory are copied to `extras/www/static`. This process is done so web servers like Apache have a single place to reference those files.
* **templates**: This folder contains the template files to generate HTML.
* **templatetags**: If this folder exists, it usually contains one or more files which contain filters. These filters can be leveraged in templates for added functionality. If you are trying to do something in the templating language and can't find a way to do it, a filter is usually a good answer.

### `crits/core` directory.

This directory contains all of the code that is not feature specific, or is critical to the core functionality of the project. Things like authentication happen in here. Views, handlers, forms, and other code that is either central to core or spans multiple features tend to land here. Some major things of note:

* **api.py**: This file handles most of the heavy lifting for the API. It handles our deserializing, serializing, authentication and authorization, and the core Resource that all other resources inherit from.
* **class_mapper.py**: This file is extremely useful for generating the appropriate class when you only know the Type or the Type and ObjectId. Instead of having to import dozens of classes, you can just import a function from class_mapper and let it handle the work for you.
* **crits_mongoengine.py**: The core functionality that makes using MongoEngine work. It contains all of the classes that need to be inherited for certain functionality to work as well as our custom tweaks to how MongoEngine behaves. If you are looking to do development, it is **critical** to review the entire contents of this file. Any and all database interaction flows through this file. We have custom overrides for reading, writing, and removing content in the database. There's also helper methods for all of the general features you find in all of the top-level objects.
* **data_tools.py**: Mostly helper functions for common data manipulation techniques.
* **fields.py**: Any custom MongoEngine fields tend to be put here. The long-term goal is that we'll use this heavily to create our own fields that do automatic validation the way we need them to, etc.
* **mongo_tools**: This is an old file that uses PyMongo instead of MongoEngine. We have found some cases where it is necessary to skip MongoEngine and work right with the MongoDB driver. These cases usually involve major changes to the schema that migrate.py cannot handle, or any interaction with GridFS that the classes cannot handle through `filedata` attributes.
* **management**: Any time we reference a _management command_ it is found in `core/management/commands`. These scripts all add major functionality that can be leveraged through `python manage.py`. Our installation and upgrade processes make heavy use of these.

## Templates

Every page in CRITs inherits from a single template:

```
crits/core/templates/base.html
```

If you are looking to create a new page, you'll be including that. In general that manages the top bar, bottom bar, nav menu, and advanced search that you see on every page.

If you are looking to make a piece of a template that will get included on more than one page (example: The Comments section for all top-level objects), then it will be worthwhile to create what we call a "widget" template. If you look at some of our Details page templates, you'll see a lot of code that looks like this:

```python
<div>
    {% include "comments_listing_widget.html" %}
</div>
```

With just a few lines in a template file you can add an entire feature.

Another thing you'll want to know is the RequestContext for CRITs. In the `crits/settings.py` file, you'll notice these additional Template Context Processors:

```python
'crits.core.views.base_context',
'crits.core.views.collections',
'crits.core.views.user_context',
```

Those functions add additional information to the RequestContext. By doing so, that information is available on every page for every template to use. If you find yourself in need of providing critical information to every page in CRITs, those functions are a good place to add them. Additionally, you can create your own function and include it in settings.py.

## Services

Services extend the functionality of CRITs. When you configure CRITs you can give it a list of directories where it can find services. You can do that through the `setconfig` management command or through the Control Panel. A web server restart is required to pick up this change since services are registered when the web server restarts.

We tend to break services up into two components:

* **Analytic Component**: These components leverage the "Analysis" tab in the UI to run some set of tools or code, generate results, and add them to the "Analysis" section for that top-level object.
* **Extension Component**: These components extend the interface in different ways to add functionality. Usually these services allow you to view the data in the system in new and interesting ways, or allow you to interact in real time with other tools/systems.

A service can have both an analytic and extension component. It really depends on what that service is designed to do. The structure of a service is usually:

* **__init__.py**: This will contain the class for your service. This is how your service is registered with CRITs. It will allow you to add configuration options for your service. If you have an analytic component, you'll add the code for that here as well.
* **DEPENDENCIES**: If your service requires dependencies above and beyond the ones required for CRITs to run, you should include them here. If people wish to use your service they'll need to read this file and install them.
* **LICENSE**: The license that your service is released under. We encourage people to release their services under the MIT license, however you may license it under any license you wish as long as it is compatible with the rest of the core code base.
* **README**: This should contain a summary of what your service does, how it does it, how to install it, and how to use it.
* **forms.py**: If you have an extension component that involves providing users with forms in the UI, you'll put them here.
* **handlers.py**: If you have an extension component and need to perform any heavy lifting (like database interaction, tool interactions, filesystem interactions, etc.) it goes here.
* **views.py**: If you have an extension component that needs to make AJAX calls, render new pages, etc. that code goes here.
* **urls.py**: If your service would like to register its own URLs (for views.py to work) you can add them here.
* **scripts**: If you would like to include scripts with your service that can be leveraged through `runscript`, you can put them in this directory.
* **templates**: The templates for rendering any content for your service in the UI. There are some special files that can be put here:
    * If you have an analytic component and you wish to render your analysis results using your own custom template, you can put it here. You can name it anything you wish as long as it is a unique name that isn't duplicated anywhere in the core project or any other services (which is why we recommend including the service name in the filename!).
    * Templates with the filename format of [name]_[top-level object name]_tab.html will be rendered on the Details pages of the top-level object provided in the filename. For example, `metacap_viewer_pcap_tab.html` will create a "Metacap Viewer" tab on the PCAP Details page.
        * If you use the word `all` for your top-level object name, it will be included in all Details pages for all top-level objects.
        * If you need to render the same tab on multiple, but not all top-level objects, it is recommended to make a single template file that you can use the `include` templating feature to include it in all of the `_tab.html` files you create.
    * Templates with the filename format of [name]_nav_items.html will be included in the Navigation Menu as a sub-menu item under **Services**. You can include as many sub-menu items in this file as you wish. These sub-menu items can open forms for input, redirect to entirely new pages, etc. It is important that the <name> be the same name as the folder for your service. For example, the `snugglefish_service` has a nav file named `snugglefish_service_nav_items.html`.