# DataCite Metadata Store (MDS) Release Notes

## v2.0.0 (1 June 2011)

### Deprecation notice
From 1 September 2011, v2 of the DataCite Metadata Store (mds.datacite.org) will be the only way to mint DOIs with DataCite. All other APIs and interfaces will be retired, including api.datacite.org, direct access to TIB's Handle server, and TIB's SOAP interface. DataCite members are still free to develop their own systems but those systems will be required to use MDS v2 as a backend.

### Major changes
1. No more beta! After fixing bugs for the last six months are ready to drop beta status
2. Support for [schema repository](http://schema.datacite.org): many versions of schemas are accepted. Please see example document [here](http://schema.datacite.org/meta/kernel-2.1/example/datacite-metadata-sample-v2.1.xml). Note that you need to declare a schema in the root element.
3. Streamlined API: based on feedback from users the API has been simplified. Only one method (POST) is used for creating and updating DOI and metadata, GET method is used for both DOI and metadata, and there are no more query parameters. Please read [the documentation](https://mds.datacite.org/static/apidoc) carefully. 
4. A new URL: [https://mds.datacite.org](https://mds.datacite.org). There are two reasons for the new location: (a) v2 is not backwards compatible with v1 (b) soon we will offer multiple services, so a single 'API' URL will not be sufficient. 
5. Please note that only v2 will receive bugs fixes. v1 will operate until the end of August 2011. Both versions share the same database so there is no need for migration.

### Minor changes
1. API documentation cleaned up. Sample code has moved to [github](https://github.com/datacite/mds/tree/master/client)
2. Better debugging and diagnostics to help diagnosing users reported problems
3. Check introduced to ensure that DOI inside metadata file matches dataset's DOI
4. Location headers included in the POST response 
5. GET methods on both /doi and /metadata
6. Only XML specifying schemas located at http://schema.datacite.org/meta in the root element will be accepted
7. DELETE metadata is idempotent (i.e. calling it repeatedly results in inactive dataset). In order to undelete, call POST again
8. Everyone can (and should) use 10.5072 for testing. It is not necessary to assign the prefix to users
9. Multiple UI improvements (e.g. list of datacentres contains number of datasets)