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