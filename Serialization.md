The serializer used (which you potentially could switch) is the flexible [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json) serializer. If you want to use it directly, you can access it via: `Client.Serializer`.

Since using this serializer, you could deserialize to `dynamic` types.

```csharp
var getResponse = client.Documents.Get("someId");

var keyvalues = client.Serializer.Deserialize<IDictionary<string, dynamic>>(getResponse.Content);
keyvalues["year"] = 2000;

var doc = client.Serializer.Serialize(keyvalues);
var putResponse = client.Documents.Put(keyvalues["_id"], doc);
```