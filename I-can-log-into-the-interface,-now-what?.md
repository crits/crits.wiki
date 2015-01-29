Now that you've logged in, you're probably wondering what some of the first things are that you should do. Here's a list of things you should tackle immediately to get started!

## Add Sources ##

Most people seem to be happy riding with the default settings for a bit and want to dive right into adding users and information. The first step to doing that is adding Sources. Sources are the key component of citing who provided you information. They also act as a list of organizations that users can be a part of. Many instances of CRITs are shared instances with several organizations sharing data and it's nice to know which organization a user is a part of.

Data restriction happens at the Source level. If a user doesn't have "Source Access" to a specific Source, they won't see it or any of the data provided by it. That's why it is our first thing to take care of!

There are a few ways to add a source:
* Click on the "gear" in the top-left of the UI (this is the Nav menu) and go to "Add New Item" -> "Source".
* Click on the "gear", expand "CRITs Control Panel", expand "Items", click on "Sources" and click the "Add SourceAccess" button.

If you do not see either Nav menu option your account is not an Administrator. You will have to log in as an Administrator, contact an Administrator to bump your access, or use the `users` management command to set your account to an Administrator.

Some people ask what good sources are. Sources in general are people, groups, or organizations which either provide you information or make information available that you acquire. Sometimes you may wish to have multiple sources for a single organization depending on how you wish to organize your data. Here's a couple Sources that might help get you started:

* VirusTotal
* Contagio

## Add Users ##

If this isn't a personal instance of CRITs you will want to add users so they can access the system. To add a user:

* Click on the "gear", expand "CRITs Control Panel", click on "Users" and click "Add User".

From here you can grant a user access to whichever Sources they need. You can also set their organization. **NOTE**: Sources are never automatically granted to the person who adds the source to the system. If you are an Administrator you do not automatically get access to all of the sources. You still need to manually add those sources to your account. This is intentional to ensure that sources aren't accidentally granted to anyone.

The default password complexity is "8 characters, at least one uppercase, one lowercase, and one number/special character".

## Browse the Control Panel ##

There are a lot of options to go over in the Control Panel. We've broken them down into sections:

### System ###
* General
  * Debug
    * This makes your UI very red-colored. This is intentional as enabling Debug allows Django to display tracebacks in the UI which can leak information. This is good for development purposes but less good in production. **NOTE**: If you do not have Debug enabled users will see a less verbose exception and the traceback is written to the `crits.log` file for the sysadmin to follow up on.
  * Email host
    * The host you are using to allow CRITs to send email to users.
  * Email port
    * The port to communicate with that host over.
  * Enable api
    * Disabled by default, this option will enable the API interface for users/scripts to access.
  * HTTP proxy
    * If CRITs needs to use a proxy to access external systems, provide it here.
  * Language code
    * If you need a different language code you can alter it.
  * Query caching
    * Caching query results will improve performance at the cost of consuming more memory (dangerous for large queries unless you are sure you have the memory to support it).
  * RAR path
    * Path to the `unrar` binary for use in unraring Samples.
  * Ticketing URL
    * If you have a ticketing system, provide a **full** URL with parameters that CRITs can append a ticket ID to. This is used for generating links to your ticketing system from within CRITs.
  * Session timeout
    * How long a user's session will persist (in hours).
  * Splunk search url
    * Similar to the Ticketing url but for splunk search queries.
  * Temp dir
    * Directory to write temp files for processing.
  * Timezone
    * Timezone you are in.
  * Zip7 path
    * Path to the `7za` binary for zipping/unzipping content.
  * Enable toast notifications
    * Will allow users to see popup notifications in the UI for subscribed content if they wish to turn it on in their Profile.
* CRITs
  * Company Name
    * Name of the company hosting this CRITs instance.
  * Classification
    * Classification of the data hosted within this instance.
  * CRITs message
    * A message that is shown on the login page.
  * CRITs email
    * The from/sender email address used when sending mail to users.
  * Text to tag on to every Email's subject line.
    * ...
  * Tag on the end or the beginning
    * Whether to add the above text to the beginning or end of the subject line.
  * DB Version
    * Read-only value showing the CRITs database version you are running.
  * Git Repo URL
    * If you are tracking a branch of CRITs, you can provide the Repo information here. Doing so will allow a "hover popup" when mousing over the "Version" at the bottom of the page. This gives you a link to the specific commit you are running.
  * Instance Name
    * The name of this CRITs instance. Used to display in the bottom bar of the UI.
  * Instance URL
    * The URL to get to this instance. Used when creating emails or generating links back to the system for external systems.
* LDAP Settings
  * LDAP TLS
    * Use TLS
  * LDAP server
    * The server to query.
  * LDAP usercn
    * The cn to use for user lookups
  * LDAP userdn
    * The dn to use for user lookups
  * LDAP update on login
    * Updates a user's information at each login
* Auth/Security
  * Allowed Hosts
    * [Django documentation here](https://docs.djangoproject.com/en/1.7/ref/settings/#allowed-hosts)
  * Invalid login attempts
    * Number of invalid login attempts before a user's account is marked inactive (can no longer authenticate successfully until an admin re-activates...cannot be changed by the user through password changes).
  * Password complexity regex
    * Regex to validate the complexity of a user's password when it is set/reset.
  * Password complexity desc
    * Description of how complex the password needs to be. Shown to the user when a password provided isn't complex enough.
  * LDAP auth
    * Attempt to authenticate a user against LDAP
      * They still need an account manually created for them in CRITs.
      * If the LDAP auth fails it will fall back to basic auth with the same credentials. This is useful for situations where your CRITs instance loses connectivity to the LDAP server or for local admin accounts.
  * Remote user
    * Use authenticated user credentials from a portal or other authenticated session that provides REMOTE_USER. Disables all other authentication methods.
  * Create unknown user
    * If a REMOTE_USER accesses the system and they do not already have an account created in CRITs, create one for them automatically. Will attempt to use LDAP settings for acquiring user information if available.
  * TOTP Web
    * If enabled, will require users to setup and use TOTP when authenticating through the web interface.
  * TOTP cli
    * If enabled, will require users to setup and use TOTP when authenticating through `runscript`.
  * Secure cookie
    * If accessing CRITs over SSL, enable this so cookies can be used securely.
* Downloading
  * Depth Max
    * If downloading objects with relationships, how deep CRITs will go down the relationship tree before stopping.
  * Total max
    * If downloading multiple objects, the total number of objects CRITs will bundle together before returning.
  * Rel max
    * If an object is to be downloaded and has more than this many relationships, CRITs will not attempt to acquire its related content.
* Service settings
  * Service Directories
    * Directories where CRITs should look for services to include when the web server starts. For example, if you do:

> mkdir /data

> cd /data

> git clone https://www.github.com/crits/crits_services

You would add `/data/crits_services` to the Service Directories.
  * Service model
    * When a service is executed, this tells python whether to use a separate process, thread, etc.
  * Service Pool Size
    * If using a thread/process pool above, the size of the pool you want to have.
* Logging
  * Log Directory
    * The directory to find the crits.log file to write to.
  * Log level
    * The max level to log.

### ITEMS ###

This section allows you to view/add/disable (where available) different items in CRITs. These items usually correspond with some selectbox/dropdown menu when adding/editing content in the system. Some of them are based on a list from an external defined vocabulary (like CybOX or STIX) and thus items are not allowed to be added/removed from them. You can, however, activate/disable items to show/hide them in the dropdown lists.

### USERS ###

This section allows you to add/edit users, as well as mark them active/inactive. Marking a user inactive prevents them from authenticating successfully.

### SERVICES ###

This section allows you to see what Services have been added to your system. It shows the state they are in letting you know whether they require further configuration to work properly or not.

* Enabled: The services is enabled for analysts to manually execute.
* Run on triage: The service will be executed by CRITs automatically when appropriate content (supported type) is added to the system.

### AUDIT LOG ###

A graphical way to browse the Audit Log. When users make changes to the system, it adds an entry in the `audit_log` collection in the database. This page allows you to browse those entries without having to query the database manually.

## Read more documentation ##

There is a ton of documentation to read through to get a solid understanding of what CRITs is and what it can do. Make sure to read the rest of the Wiki documentation. It has a lot of valuable nuggets to help you in your journey. And if you have a question that isn't answered on the wiki, submit an issue so we can add it!