**The Role of Structured Data Exchange in CRITs**
---------------------------------------------
The purpose of this document is to detail the level at which the structured data exchange formats are implemented within CRITs, and to provide some of the rationale behind the decisions for the way that they have been implemented.  Some of the exchange formats were first introduced into CRITs version 2.5 (released July 2013) and the implementation has changed little since that time.

At present, CRITs incorporates three of the exchange formats:
* CybOX v2.0.0
* STIX v1.0.0
* TAXII v1.0 Draft-1

**CybOX**
-----
With the exception of a few CRITs specific objects (e.g. Base64 Alphabet, C2 URL) the names of all of the CRITs Objects directly correspond to a CybOX object.  For example, the CybOX DNSCacheObj is the 'DNS Cache' object type in CRITs.  As for the information that is stored within a CRITs Object, in most cases it does not coincide with its corresponding CybOX object.  The rationale for this it twofold.  Firstly, the initial focus for CRITs development was to support a specific set of threat data types - malware samples, malicious email and C2 indicators.  CybOX objects that did not fall into that scope were not fully implemented.  Secondly, the primary use of CybOX is in the import and export of data from CRITs, for which CRITs relies
heavily on the python-cybox package to do the translation.  At the time of the CRITs v2.5 release, the python-cybox package supported the following limited set of CybOX objects:

* ArtifactObj: specifically the Raw_Artifact to support transfer of binary file content.
* FileObj: specifically the File_Name, Size_In_Bytes and Hashes types to represent metadata for binary files.
* EmailMessageObj: specifically the Header, Raw_Header and Raw_Body types to support sharing of email message information.
* AddressObj: specifically the Address_Value type with attributes:
    * asn
    * atm
    * cidr
    * e-mail
    * mac
    * ipv4-addr
    * ipv4-net
    * ipv4-net-mask
    * ipv6-addr
    * ipv6-net
    * ipv6-net-mask
    * ext-value
* URIObj: specifically the Value type with attributes:
    * URL
    * General URN
    * Domain Name

At present, the above remains the specific CRITs object information that can be reliably translated to/from CybOX.

Finally, CRITs provides the ability to relate objects to one another for the purpose of allowing analysts to create logical groupings of objects.  CRITs relies upon the ObjectRelationshipEnum within the CybOX default vocabularies to express these relationship types (e.g. Created_By, Related_To, Downloaded_From).


**STIX**
----
The primary focus of the STIX implementation within CRITs is to serve as container for aggregating a set of CRITs objects to share.  As with CybOX, the components of STIX that were implemented were those that supported the immediate need to encode the given set of CRITs objects.  Therefore, CRITs recognizes the following set of STIX_Header types, that serve as metadata for the object set being encoded:

* Title
* Package_Intent
* Description
* Identity
* Produced_Time
* Tool
* Information_Source

As well as the following STIX constructs:
* Observables: as a container for ArtifactObj, FileObj and EmailMessageObj
* Indicators: as a container for AddressObj and URIObj

The CRITs equivalent to a STIX document is an Event.  An Event serves as a means to gather a set of related objects into a single logical grouping. Each CRITs Event is assigned a type, which is pulled from the STIX
PackageIntentEnum.  When CRITs performs STIX import/export functions, it equates the STIX document to an Event, but will only handle the objects and constructs outlined in this document. 


**TAXII**
-----
TAXII is implemented as a CRITs service.  When sharing information from CRITs via TAXII, it requires that all of the objects be contained within a CRITs Event, match one of the CybOX objects above and be marked as CRITs releasable.  CRITs will generate a STIX document from the information, wrap it in a TAXII message and transmit it to the TAXII server defined for the CRITs server.  The current TAXII service only allows a single TAXII server to be defined and requires that the STIX payload be SMIME encrypted.  CRITs also incorporates a TAXII agent to retrieve messages from the defined TAXII server and import corresponding STIX documents.


**Next Steps**
----------
Since the initial implementation, TAXII, STIX, CybOX and CRITs have all evolved to meet the demands of the user community.  As a result, there is now a need to revisit the ways in which these structure data exchange
formats were implemented to make the best use of subsequent updates.  In addition, as a result of working with the initial implementation, we have gathered feedback to determine which capabilities should be
added/modified/removed to best support the needs of the analyst.  Some of the updates that we've identified are:

* Ensure compliance with latest versions of the TAXII, STIX and CybOX standards.
* Expand CRITs coverage of CybOX objects.
* Expand CRITs coverage of STIX, with respect to constructs that can be consumed and generated.
* Enable TAXII service support for multiple exchanges, multiple feeds/exchange, etc.
* Enable TAXII service support for feed discovery and subscription.
* Enable more granular sharing of CRITs objects beyond just Events.
* Determine the role of MAEC as it relates to CRITs.