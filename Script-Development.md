CRITs scripts have a very simple structural requirement. An example script:

```python
from optparse import OptionParser
from crits.core.basescript import CRITsBaseScript


class CRITsScript(CRITsBaseScript):
    def __init__(self, username=None):
        self.username = username

    def run(self, argv):
        parser = OptionParser()
        parser.add_option(...)
        (opts, args) = parser.parse_args(argv)
```

The script **must** contain a `CRITsScript` class that inherits from `CRITsBaseScript`. It must have an `__init__` that takes in a `username`. This is always passed into the script by `runscript` after authentication is successful. This will allow you to audit all of the events that occur from running your script and attribute them to the appropriate user.

The `CRITsScript` class **must** have a `run` method that takes in the arguments that were passed to your script. In the above example you can see that our script can take an option. We use `OptionParser()` to parse the arguments provided.

After that, your script can do whatever it needs to function. You can import other features of CRITs into your script and do whatever you need. It is highly recommended that anything involving reading from or writing to the database is limited to the source access of the username passed into the script.

One thing to note: If you are writing anything to the database using the MongoEngine classes, you can attribute that write to the authenticated user by passing the username into the `.save()` function. Example:

```python
s = Sample.objects().first()
s.filename = "foo.txt"
s.save(username=self.username)
```

If a username is not provided, there will not be an audit trail to follow. You can use this to your advantage if your script does mass quantities of writing to the database and you do not want it to be so chatty.