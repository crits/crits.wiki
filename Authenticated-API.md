## API

CRITs comes with an authenticated API. The API leverages Tastypie. A lot of the features of Tastypie are overridden by CRITs code for our needs. More information on Tastypie can be found here:

http://tastypieapi.org/

Users can visit their profile page and generate API keys for their necessary tasks. Each API key can be revoked if that key becomes compromised or the user no longer wishes to use it.

If you are using a web browser to access the API and you have an authenticated CRITs session already, you do not have to provide authentication information to utilize the API. To provide authentication information, append the following to your requests:

```
&username=<username>&api_key=<api_key>
```

Where `<username>` is your username, and `<api_key>` is the API key you wish to use.

### API URLs

The URL structure for the API comes in this form:

```
/api/<version>/<resource>/...
```

The `<version>` comes in the form of v# where # is the API version you
are using.

The `<resource>` is the content you wish to utilize within CRITs. Currently the available resources are:

* campaigns
* certificates
* domains
* emails
* events
* indicators
* ips
* pcaps
* raw_data
* samples
* targets

For example, if you wanted to get a list of campaigns, you would use:

```
/api/v1/campaigns/
```

This would return a list of campaigns in JSON format. If you wish to change the format to something else, you would append `?format=<format>` where `<format>` is the format you want the data returned to you in. We currently support the following formats:

* json
* yaml
* xml
* stix

If you choose the stix format, you will get a single stix document from the API which contains all of the objects returned from that API call.

If you wish to get information about a single document, you would use:

```
/api/v1/campaigns/<object_id>/
```

If the results of the GET request have a file in GridFS, you can download them by appending `?file=1` on the end. **By default the file(s) will be returned to you in raw format.** If you wish to adjust which format the files are in when sent to you, you can append `&file_format=<format>` where `<format>` is one of 'base64', 'zlib', and 'invert'. The result will be a zip file with a password of 'infected' containing all of the files found with your GET request. If you query for just a single document you will still get a zip file with the same password. If there is an issue generating the zip file (whether due to no files being found, or some other error) you will get a non-zip file which contains any issues.

Queries against the API are done via GET requests. If you wish to upload content to the system through the API, you must use a POST.

### Searching Using GET Parameters

If you wish to limit the results of your GET request by the value of one or more fields, you can do so by adding more parameters. The format is similar to how you use search operators in the global search box. Here's an example:

```
/api/v1/samples/?c-campaign.name=Bad Guys&c-filename=foo.txt
```

You'll notice a couple things here. The first is that there is a `c-` in front of the field name. This tells the API that this parameter should be used as a field to search against to limit your results. Second is that there is no operators for defining AND or OR. Currently this only supports AND operations. In our example, only samples with a Campaign Name of "Bad Guys" AND a filename of "foo.txt" will be returned to us. Finally, in this format the fields are both full matches.

As long as you have a "c-" in front of the parameter, you can search against any field in the database, whether it is a CRITs supported field or not!

If you wish to use regex, you can add `&regex=1`. This will convert *all* `c-` parameters to regex searches (except those with comparison operators which is explained below).

```
/api/v1/samples/?c-campaign.name=Bad&c-filename=foo&regex=1
```

This will find all Samples where the filename contains "foo" and the Campaign Name contains "Bad".

If you wish to use the MongoDB comparison operators ('gt', 'gte', 'lt', 'lte','in', 'nin'), you can use the syntax `__<operator>` when defining your field. Some examples:

```
/api/v1/samples/?c-size__lte=100
/api/v1/samples/?c-bucket_list__in=foo,bar
```

**Note**: Using a comparison operator will override `&regex=1` so none of the fields which use comparison operators will be converted into regex.

### Limiting GET Request Results

If you wish to limit the fields in the results of your GET request, you can use two features:

**only**: Only populate these and any required fields.
**exclude** Do not populate these fields if they are not required.

For example:

```
/api/v1/samples/?only=filename,mimetype,md5
```

Will only populate those and any required fields for each document. The inclusion of required fields is intentional. The classes expect that these fields are populated if they are required and do not have a default value to set, so if you do not include them they will complain.

You can combine both only and exclude. The result will be all of the fields from only as long as they aren't in the exclude list, combined with any required fields.

### POST Examples:

cURL:

```bash
curl -F "filedata=@/path/to/file.pcap" -F "source=<your source>" \
http://localhost:1337/api/v1/pcaps/\?username\=<your username>\&api_key\=<your api key>
```

Python Script:

```python
import requests

url = 'http://localhost:8000/api/v1/pcaps/'
files = { 'filedata': open('/path/to/file.pcap', 'rb') }
data = {
        'api_key': '<your api key>',
        'username': '<your username>',
        'source': '<source name>'
       }

r = requests.post(url, data=data, files=files)
```

### Common POST Parameters

These parameters are frequently used across most top-level objects in CRITs.

**bucket_list**: Comma-separated list of buckets.

**source**: Name of the source which provided this information.
* should be a source already in your CRITs instance.

**method**: Method in which the information was acquired from the source.

**reference**: Reference for the source of the information.

**campaign**: Campaign associated with this information.

**confidence**: Campaign confidence associated with this information.
* must be one of "low", "medium", or "high"

**ticket**: Associated Ticket.

### Campaign API

GET:

```
/api/v1/campaigns/
/api/v1/campaigns/<object_id>/
```

POST:

```
/api/v1/campaigns/
```

Unique POST Parameters:

**aliases**: Comma-separated list of campaign aliases.

**description**: Description of the campaign.

**name**: Name of the campaign.

### Certificate API

GET:

```
/api/v1/certificates/
/api/v1/certificates/<object_id>/
```

POST:

```
/api/v1/certificates/
```

Unique POST Parameters:

**description**: Description of the certificate.

**filedata**: The certificate.

**related_id**: ObjectId of the related top-level object.

**related_md5**: MD5 of the related top-level object if it has one.

**related_type**: The CRITs type of the related top-level object.

**relationship**: The type of relationship.

### Domain API

GET:

```
/api/v1/domains/
/api/v1/domains/<object_id>/
```

POST:

```
/api/v1/domains/
```

Unique POST Parameters:

**add_indicators**: If you wish to add Indicators to the system for this information.

**add_ip**: Tell the API that you are also adding an IP related to this domain.

**domain**: The domain name.

**ip**: The IP you want to relate to this domain.

**ip_source**: The source of the IP.

**ip_method**: The method in which you acquired this IP from the source.

**ip_reference**: The reference about this IP source.

**same_source**: If you want the IP to have the same source as the domain.

### Email API

GET:

```
/api/v1/emails/
/api/v1/emails/<object_id>/
```

POST:

```
/api/v1/emails/
```

Unique POST Parameters:

**upload_type**: One of "eml", "msg", "raw", "yaml", "fields".

**filedata**: The email in EML, Raw, or YAML format.

**email_id**: The ObjectId of the email if it is in YAML format and exists already.

**password**: The password for the attachment if this is an MSG file.

If you are uploading a type of "fields", you can include these parameters but only "date" is required:

**date**: The Date field.

**to**: The To field.

**cc**: The CC field.

**from**: The From field.

**sender**: The Sender field.

**subject**: The email subject.

**reply_to**: The Reply-To field.

**helo**: The HELO.

**boundary**: The Boundary.

**message_id**: The email Message-ID

**raw_header**: The raw header of the email.

**raw_body**: The raw body of the email.

**originating_ip**: The Originating IP field.

**x_originating_ip**: The X-Originating-IP field.

**x_mailer**: The X-Mailer.

### Event API

GET:

```
/api/v1/events/
/api/v1/events/<object_id>/
```

POST:

```
/api/v1/events/
```

Unique POST Parameters:

**description**: Description of the event.

**event_type**: Type of Event.

**date**: Date of the event.

**title**: Title of the event.

### Indicator API

GET:

```
/api/v1/indicators/
/api/v1/indicators/<object_id>/
```

POST:

```
/api/v1/indicators/
```

Unique POST Parameters:

**add_domain**: Add a Domain to CRITs if this is a domain indicator.

**add_relationship**: Add a relationship if this is a Domain, IP, etc.

**indicator_confidence**: The confidence level of this Indicator.
* Must be one of "unknown", "benign", "low", "medium", "high".

**indicator_impact**: The impact level of this Indicator.
* Must be one of "unknown", "benign", "low", "medium", "high".

**type**: The type of the Indicator.

**value**: Indicator value.

### Indicator Activity API

POST:

```
/api/v1/indicator_activity/
```

Unique POST Parameters:

**object_id**: The ObjectId of the Indicator to add activity to.

**start_date**: The start datetime of the activity.

**end_date**: The end datetime of the activity.

**description**: A description of the activity.

### IP API

GET:

```
/api/v1/ips/
/api/v1/ips/<object_id>/
```

POST:

```
/api/v1/ips/
```

Unique POST Parameters:

**add_indicator**: Add this IP as an Indicator.

**indicator_reference**: Reference for the source of the Indicator.

**ip**: IP Address.

**ip_type**: Type of IP Address.

### Object API

POST:

```
/api/v1/objects/
```

Unique POST Parameters:

**crits_type**: The type of top-level object to add this object to.

**crits_id**: The ObjectId of the top-level object to add this object to.

**object_type**: The Object Type of this object.

**source**: The name of the source adding this information.

**method**: The method of acquiring this information, or tool used to generate it.

**reference**: The reference to this data (or the name of the file you are uploading).

**add_indicator**: Also add as an Indicator if it is an Indicator type (boolean).

**filedata**: The file you are uploading if this Object Type is a file.

**value**: The value of the Object you are uploading (if no filedata).

### PCAP API

GET:

```
/api/v1/pcaps/
/api/v1/pcaps/<object_id>/
```

POST:

```
/api/v1/pcaps/
```

Unique POST Parameters:

**filedata**: The PCAP.

**related_id**: ObjectId of the related top-level object.

**related_md5**: MD5 of the related top-level object if it has one.

**related_type**: The CRITs type of the related top-level object.

**relationship**: The type of relationship.

### Raw Data API

GET:

```
/api/v1/raw_data/
/api/v1/raw_data/<object_id>/
```

POST:

```
/api/v1/raw_data/
```

Unique POST Parameters:

**upload_type**: One of "metadata" or "file".

**copy_relationships**: Copy the relationships of the linked raw data version.
* Requires a link_id

**data**: The raw data if the upload type is "metadata".

**description**: Description of the raw data.

**filedata**: The raw data if the upload type is "file".

**link_id**: The Link ID of an existing version of this raw data.

**title**: Title for the raw data.

**tool_details**: Details about the tool.

**tool_name**: The tool, utility, or host of the raw data.

**tool_version**: The version of the tool, utility, or host of the raw data.

### Relationship API

POST:

```
/api/v1/relationships/
```

Unique POST Parameters:

**left_type**: The type of the first top-level object in the relationship.

**left_id**: The ObjectId of the first top-level object in the relationship.

**right_type**: The type of the second top-level object in the relationship.

**right_id**: The ObjectId of the second top-level object in the relationship.

**rel_type**: The relationship type.

**rel_date**: The date the relationship applies (optional).

### Sample API

GET:

```
/api/v1/samples/
/api/v1/samples/<object_id>/
```

POST:

```
/api/v1/samples/
```

Unique POST Parameters:

**upload_type**: One of "metadata" or "file".

**filename**: The name of the file if this is a "metadata" upload.

**:md5**: The MD5 of the file if this is a "metadata" upload.

**filedata**: The sample if the upload type is "file".

**:password**: The password to unzip the file if it is zipped and the upload type is "file".

**file_format** The format of the file if the upload type is "file".
* Must be one of "zip", "rar", or "raw".

**parent_md5**: The MD5 of the parent sample if this was an embedded sample.

### Service API

POST:

```
/api/v1/services/
```

Unique POST Parameters:

**object_type**: The type of top-level object you are updating.

**object_id**: The ObjectId to search for.

**analysis_id**: The ID of the analysis task you want to update.

**result**: The 'result' contents of your analysis result.

**result_type**: The 'Type' of your result.

**result_subtype**: The 'subtype' of your result.

**log_message**: The contents of the log message.

**log_level**: The level of the log (defaults to 'info').

**status**: The status to set the task to when it is finished.
* Must be one of "error" or "completed"

**finish**: Set to "1" to note that this task is finished and to mark it "complete".

If you include the "result" field, you will be required to also provide the
"result_type" and "result_subtype". Also, if you include the "log_message"
field, "log_level" will be set to "info" if it is not provided.

### Target API

GET:

```
/api/v1/targets/
/api/v1/targets/<object_id>/
```

POST:

```
/api/v1/targets/
```

Unique POST Parameters:

**firstname**: Target first name.

**lastname**: Target last name.

**division**: The division of an organization the Target is a part of.

**department**: The department of an organization the Target is a part of.

**email_address**: The email address of the Target.

**organization_id**: The ID of the organization if they have one.

**title**: The job title of the Target.

**note**: Notes about the Target.