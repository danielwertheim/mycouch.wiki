## v0.1.0 - Soon
- Basic document CRUD functionality
- Being able to query views and system views like `all_docs`.
- Conventions for `_id` and `_rev` in entities, e.g `Artist` should support `ArtistId, Id, EntityId, DocumentId`
- Automatically injection of `$doctype` in document when saving entities.

## v0.2.0 - Also quite soon
- Batch operations (http://wiki.apache.org/couchdb/HTTP_Bulk_Document_API)
- Security: Builtin support by the `BasicHttpClientConnection` to handle `username:pwd` for use with basic authentication.

## v0.3.0 - A bit more far away
- Register multiple databases in one client, for multi querying cababilities
- Caching
- CouchDb changes API
- Attachments