After installing the NuGet, just create an instance of `MyCouch.Client` and pass it the URL of your database.

```csharp
using (var client = new Client("http://127.0.0.1:5984/test"))
{
    //Consume here
}
```

The `Client` is designed to mimic CouchDb terminology as much as "possible", hence it uses names as `Post & Put` instead of `Insert & Update`.

The `Client` is "divided" in contexts of: `Databases, Documents & Views`; where each "grouping" contains operations related to them.