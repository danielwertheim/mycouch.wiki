Semantic versioning is used. See http://semver.org for more info. Basically this means that version format is:
_v[Major].[Minor].[Patch]_ and as long as Major hasn't been bumped, you should be able to update without any breaking API changes.

Breaking API changes may though be introduced until `v1.0.0`, without bumping major.

## v0.3.0 - 2013-05-05
- Support for batch operations (http://wiki.apache.org/couchdb/HTTP_Bulk_Document_API) by using `BulkCommand` via `Client.Documents.Bulk(cmd):BulkResponse`.
- Separated `Documents` and `Entities` by creating `Client.Entities`.
- Simplified queries of views for JSON by not having to specify `<string>`. If you want view result as JSON, you can now do `Client.Views.RunQuery(query)` instead of `Client.Views.RunQuery<string>(query)`

## v0.2.1 - 2013-05-01
- Fix/removed unnecessary use of async/await.

## v0.2.0 - 2013-05-01
- You can now inject custom `IConnection` implementations. E.g if you wan't to have some custom headers etc or wrap the connection for logging, diagnostics....what ever.
- The `BasicHttpClientConnection` now supports `username:pwd` for use with basic authentication via the URL, e.g. `http://username:password@localhost:5984/testdb`

## v0.1.0 - 2013-04-27
First release which has support for `Post, Put, Delete, Get and queries of views`. Please note it's an early release.