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

## The core `crits` directory.

This is where most of the magic happens. Each top level object or major feature has its own directory. This allows us to, as best as possible, keep the code for that top-level object or feature contained in a single space. Historically there has been a lot of bleeding of code across directories to support top-level object integration between each other (ex: Creating Indicators out of Domains, IPs, Objects, etc.).

The common structure for a directory is:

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