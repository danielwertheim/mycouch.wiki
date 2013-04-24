## Install using NuGet
When done with `v0.1.0` the driver will be distributed using NuGet.

## Get connected
After installing the NuGet, just create an instance of `MyCouch.Client` and pass it the URL of your database.

```csharp
using (var client = new Client("http://127.0.0.1:5984/test"))
{
    //Consume here
}
```

The `Client` is designed to mimic CouchDb terminology as much as "possible", hence it uses names as `Post & Put` instead of `Insert & Update`.

The `Client` is "divided" in contexts of: `Databases, Documents & Views`; where each "grouping" contains operations related to them. So, lets say we would like to insert a new document, then you would use any of the `POSTs` found under the `Documents` API.

```csharp
client.Documents.Post(json);
//or
client.Documents.Post(myEntity);
```

## Asynchronous vs Synchronous 
Underneath, the new `async HttpClient` found in .Net v4.5 is used and almost every operation in the driver exists in two forms; one synchronous and one asynchronous:

```csharp
client.Documents.PostAsyn(json);
//or
client.Documents.PostAsync(myEntity);
```

## Documents vs Entities
The driver lets you work with pure JSON documents but it also lets you work with entities/POCOs. When using the native JSON API, you are responsible for ensuring the JSON contains required members, like: `_id, _rev` etc. When using the entity API, you get some help.

### Entities
You don't have to extend any base-class or implement any interface but it's required that the class contains a string property for the `_id` and one for the `_rev`.

#### _id
The `_id` property could be named:

- `_id`
- `[EntityName]Id`
- `DocumentId`
- `EntityId`
- `Id`

Please not that order is important. Hence `_id` has more precedence than `Id`.

A quick note about the values of id's. **You are in charge of the** `_id` value. If you don't provide one, CouchDb will assign one for you.

#### _rev
The `_rev` property could be named:

- `_rev`
- `[EntityName]Rev`
- `DocumentRev`
- `EntityRev`
- `Rev`

Please not that order is important. Hence `_rev` has more precedence than `Rev`.

This is something you can override, by injecting a custom implementation of `IEntityMember` and assign them to the `Client.EntityAccessor : IEntityAccessor`.

#### $doctype
When storing an entity, the driver will automatically inject a property into the JSON document, called: `$doctype`. The value of it will be the value of the entity name (not full name). This is useful for filtering logic when you start designing your `views` and their `map` functions.

## Serialization
The serializer used (which you potentially could switch) is the flexible [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json) serializer. If you want to use it directly, you can access it via: `Client.Serializer`.

Since using this serializer, you could deserialize to `dynamic` types.

```csharp
var getResponse = client.Documents.Get("someId");

var keyvalues = client.Serializer.Deserialize<IDictionary<string, dynamic>>(getResponse.Content);
keyvalues["year"] = 2000;

var doc = client.Serializer.Serialize(keyvalues);
var putResponse = client.Documents.Put(keyvalues["_id"], doc);
```

## Samples
Have a look in [The simple console sample](https://github.com/danielwertheim/mycouch/blob/develop/src/Samples/MyCouch.ConsoleSamples/Program.cs) to get a quick overview of how the client is used to work with documents, entities and views.