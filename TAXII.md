CRITs does not support TAXII natively. If you wish to use TAXII you will need to use the TAXII Service which is contained within the crits_services repository.

### DISCLAIMER

The TAXII Service was written years ago as a "proof of concept" for assistance with testing libtaxii was it was originally developed. Since then libtaxii has gone through a lot of changes and TAXII implementations have started to pop up. The core group of CRITs developers currently do not run or use TAXII so development on the service to keep it "up-to-date" and "feature rich" is not there. **As such, you will most likely not be able to connect to new TAXII servers with the current implementation of the TAXII Service.**

If you wish to have CRITs connect to TAXII servers, it will require code changes. We would be happy to discuss (and have discussed already with folks) on what changes we think the TAXII Service needs to be usable, supportable, and scalable. If anyone is willing to write or contribute code to help TAXII along, we'd be happy to take a look via pull requests and give you some help/direction so that code can eventually be merged into the project.