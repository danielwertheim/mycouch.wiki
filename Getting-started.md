After installing the NuGet, just create an instance of `MyCouch.Client` and pass it the URL of your database.

```csharp
using (var client = new Client("http://127.0.0.1:5984/test"))
{
    //Consume here
}
```