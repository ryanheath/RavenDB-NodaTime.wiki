Just like any other data you might keep in RavenDB, you can build indexes to query your data.

You can use RavenDB's LINQ API as normal.  This will work with both static and dynamic indexes. For example:

```csharp
Instant now = SystemClock.Instance.Now;
var results = session.Query<Foo>().Where(x=> x.Instant <= now);
```
You can also refer to Noda Time types in your data when building a static index definition, such as when inheriting from `AbstractIndexCreationTask`.

### Limitations

Please review the list of [[Current Limitations]].

### Special Handling of `ZonedDateTime`

The `ZonedDateTime` class is persisted into RavenDB as a JSON compound structure.  For example:

```json
{
  "MyZonedDateTime" : {
      "OffsetDateTime" : "2013-08-04T15:33:00.1234567-07:00",
      "Zone" : "America/Phoenix"
    }
}
```

When using it in a dynamic query, you will need to use `.ToInstant()`.  Example:

```csharp
ZonedDateTime zdt = // ... your ZonedDateTime instance
var results = session.Query<Foo>()
                     .Where(x => x.MyZonedDateTime.ToInstant() == zdt.ToInstant());
```

In a static index, you can offer more control by directly mapping the `OffsetDateTime` portion:

```csharp
Map = foos =>
    from foo in foos
    select new
    {
      MyZonedDateTime = AsDocument(foo)["MyZonedDateTime"]
                            .Value<DateTimeOffset>("OffsetDateTime")
    };
```

Now when you query, you do not need to call `.ToInstant()`:

```csharp
ZonedDateTime zdt = // ... your ZonedDateTime instance
var results = session.Query<Foo, FooIndex>()
                     .Where(x => x.MyZonedDateTime == zdt);
```

You can find examples of both of these in [the unit tests](https://github.com/mj1856/RavenDB-NodaTime/blob/master/Raven.Client.NodaTime.Tests/NodaZonedDateTimeTests.cs)