# MDS Release Notes

## v2.0.0 (1st June 2011)

### Major changes
1. No more beta! After fixing bugs for the last 6 months are are finally ready to drop beta status.
1. A new URL: [https://mds.datacite.org](https://mds.datacite.org). There are two reasons: (a) v2 is not backwards compatible with v1 (b) soon we will have more services the only Metadata Store (e.g. search). Each service will provide user interface for humans and API for machines, thus there will be more then one API. Please note that only v2 will receive bugs fixes. v1 will operate till end of August 2011. Both versions share the same database so there is no need for migration.
1. Support for [schema repository](http://schema.datacite.org): many versions of schemas are accepted - please see example document [here](http://schema.datacite.org/meta/kernel-2.1/example/datacite-metadata-sample-v2.1.xml), notice how you need to declare schema in root element.
1. Streamlined API: based on early users' feedback the API is simplified - only one method (POST) for create and update DOI and metadata, GET method for both DOI and metadata, no more query params. Please read carefully [the documentation](https://mds.datacite.org/static/apidoc). 

### Minor changes
1. API documentation cleaned up: sample code moved to [github](https://github.com/datacite/mds/tree/master/client)
1. Better debugging and diagnostics to help diagnosing users reported problems
1. Check if DOI inside metadata file matches dataset's DOI
1. Location header in POST response 
1. GET methods on both /doi and /metadata
1. Only XML specifying schemas located at http://schema.datacite.org/meta in the root element will be accepted
1. DELETE metadata is idempotent i.e. calling it repeatedly results in inactive dataset (in order to undelete call POST again)
1. Everyone can (and should) use 10.5072 for testing - no need to assign this prefix
1. multiple UI improvements e.g. list of datacentres contains number of datasets

### Deprecation notice

By end of August 2011 v2 will become the only way to mint DOIs with DataCite. All other APIs and interfaces will be retired by end of August 2011. This includes direct access to TIB's Handle server and TIB's SOAP interface. DataCite members are still free to develop their own systems but those systems will be required to use MDS v2 as a backend.
