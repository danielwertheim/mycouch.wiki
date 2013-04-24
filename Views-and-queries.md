In CouchDb, you query views. You don't run ad-hoc queries, hence in the driver, you query your database using the `Client.Views` API.

## Create a model
Lets start with creating a model (you could work with plain JSON):

```csharp
public class Artist
{
    //Could be _id, ArtistId, DocumentId, EntityId, Id
    public string ArtistId { get; set; }

    //Could be _rev, ArtistRev, DocumentRev, EntityRev, Rev
    public string ArtistRev { get; set; }

    public string Name { get; set; }

    public Album[] Albums { get; set; }
}

public class Album
{
    public string Name { get; set; }
}
```

## Create a view
Now let's define a simple view, that per artist returns it's albums:

```js
{
    "_id": "_design/artists",
    "language": "javascript",
    "views": {
        "albums": {
            "map": "function(doc) {  if(doc.$doctype !== 'artist') return;  emit(doc.name, doc.albums);}" 
        }
    }
};
```

Since views are stored in a design document in CoucDb, you can insert/create them using the client:

```csharp
client.Documents.Post(designDocumentAsJson);
```

## Query the view
There are two ways to query a view. Either a two step process: `(1) Client.Views.CreateQuery + (2) Client.Views.RunQuery` or just `Client.Views.Query<>()`.

### CreateQuery + RunQuery vs Query
Why are there two ways? Well the simplified `Query<>()` method will use the first construction for you, so there's kind of just one version. But the two step process lets you work freely with the `IViewQuery` and configure it depending on state in your application. It also allows you to execute/run the query against multiple databases. To do that, you would create the query using one client, and the just execute it against whatever database you want using `RunQuery`. Hence, the query is not attached to a certain database.