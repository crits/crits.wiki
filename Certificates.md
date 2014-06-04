Certificates can range from tracking domain certificates, to those extracted from files like Mach-O binaries. As long as you consider it a Certificate, you can store it in CRITs.

When a Certificate is uploaded, CRITs will automatically assign metadata to it:

* **Filename**: The filename used during the upload.
* **Filetype**: The filetype determined by libmagic.
* **Size**: The size of the file.
* **MD5**: The MD5 of the file.

You can also provide a **description** of the Certificate if you wish. By leveraging the Relationships feature you can relate this Certificate to any other data in the system. If you happened to pull this Certificate out of a PCAP file and it belongs to a Domain you track in CRITs, you can relate it to both the PCAP file and the Domain. This helps paint a broader picture of where this Certificate is being used and where it came from.