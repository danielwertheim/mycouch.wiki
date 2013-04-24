The client uses HTTP to communicate with CouchDb. So every command you invoke will generate a `HTTP-request` which will return a `HTTP-response`. What you will get in return is also a response. There are different kind of response: `ViewQueryResponse, DocumentResponse, SingleDocumentResponse ...` but they all implement `IResponse`.

Lets look at an example:

```csharp
var getDocumentResponse = client.Documents.Get("someid");
//or
var getEntityResponse = client.Documents.Get<Artist>("someid");
```

If you use a `DEBUG` compiled version of the driver, and invoke you invoke a `ToString()` on a `response`, you will see something like this:

```
ADD OUTPUT HERE
```

So, _with every invoke of a command you get a response_ having information about the request (URI etc); if it was `successful` or not; any `error` and `reason`; and if a document should be returned, it's located in the `Content` or in case of an entity, in the `Entity`.