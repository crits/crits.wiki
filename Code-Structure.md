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

