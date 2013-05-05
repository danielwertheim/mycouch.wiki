**Note**, this page only contains How-to's for API documentation see ["Documentation"](documentation).

## Prerequisites
Basically you need two things:

* Access to a running CouchDb server.
* An app that can run .Net code so that you can use the [NuGet MyCouch](http://nuget.org/packages/mycouch).

### Install CouchDb
It really is a breeze. Takes like 5min to get a single node up and running. Just head over to CouchDb and [download an installation package](http://couchdb.apache.org/#download) and install it. **Note though**, that the basic install comes with an ["Everyone is an Admin"](http://guide.couchdb.org/draft/security.html) mode.

### Create an app
Well, this is up to you. MVC App, Console....

## The model
The sample model we will use is about music. This might change, but for now it's music related.

```csharp
public class Artist
{    
    public string ArtistId { get; set; }
    public string ArtistRev { get; set; }
    public string Name { get; set; }
    public Album[] Albums { get; set; }
}

public class Album
{
    public string Name { get; set; }
    public int TotalMinutes { get; set; }
}
```

I have chosen to name the required `Id-` and `Revision-` properties: `ArtistId` and `ArtistRev`. In CouchDb they are called `_id` and `_rev`. By default `MyCouch` will accept: `_id, ArtistId, DocumentId, EntityId, Id` and ditto for `_rev`.  If you don't like it, you can change the convention. Read more about `_id` and `_rev` [in the documentation](documentation#documents-vs-entities).

## Insert data
Inserting is done via a `Post`. You can also achieve an insert using `PUT` which will insert the doc if it doesn't exist.

SAMPLE

## Update data
Updating is done using a `Put`.

SAMPLE

## Delete data
Deleting documents is achieved using `Delete`.

SAMPLE

## Query data
Text