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

## Asynchronous  vs Synchronous 
Underneath, the new `async HttpClient` found in .Net v4.5 is used and almost every operation in the driver exists in two forms; one synchronous and one asynchronous:

```csharp
client.Documents.PostAsyn(json);
//or
client.Documents.PostAsync(myEntity);
```

## Sample
Have a look in [The simple console sample](https://github.com/danielwertheim/mycouch/blob/develop/src/Samples/MyCouch.ConsoleSamples/Program.cs) to get a quick overview of how the client is used to work with documents, entities and views.