Just like any other data you might keep in RavenDB, you can build indexes to query your data.  You can use RavenDB's LINQ API as normal, and it will work with both static and dynamic indexes. For example:

```csharp
Instant now = SystemClock.Instance.Now;
var results = session.Query<Foo>().Where(x=> x.Instant <= now);
```

### Static Indexes
You can use Noda Time types in your data when building a static index definition, such as when inheriting from `AbstractIndexCreationTask`.

By default, RavenDB doesn't know anything about Noda Time.  So any types it encounters will be evaluated as if they were the non-Noda equivalents:
 - An `Instant` will be treated as if it were a `DateTime` with `Utc` kind.
 - `LocalDateTime` and `LocalDate` types will be treated as if they were a `DateTime` with `Unspecified` kind.
 - `OffsetDateTime` will be treated as if it were a `DateTimeOffset`.
 - `LocalTime`, `Duration`, and `Offset` will be treated as if they were a `TimeSpan`.

By default, if you try to execute any methods or traverse any properties of Noda Time types from within the index definition, you will get an error.  In other words, you cannot just do this:
```csharp
Map = foos =>  from foo in foos
               select new {
                   foo.MyInstant.InZone(...).LocalDateTime
               }
```
While the `Instant` type does have an `.InZone()` method, it will not be found when the RavenDB server attempts to execute the index.  This is because the *server* sees the `MyInstant` property as a `DateTime`, not as an `Instant`.

To work around this, a bundle has been developed that gives RavenDB access to the Noda Time types.  After installing the bundle (see [[Bundle Installation]]), you can get full access to the Noda Time functionality from within your index.  But first you must use an extension method to tell RavenDB what input type you have.  For example, here is how can convert an instant to several different time zones:

```csharp
public class Foo_ByDate_MultiZone : AbstractIndexCreationTask<Foo, Result>
{
    public Foo_ByDate_MultiZone()
    {
        Map = foos =>
              from foo in foos
              let zones = DateTimeZoneProviders.Tzdb
              let instant = foo.Instant.AsInstant()
              select new
              {
                  foo.Instant,
                  DateTimePacific = instant.InZone(zones["America/Los_Angeles"]).LocalDateTime.Resolve(),
                  DateTimeMountain = instant.InZone(zones["America/Denver"]).LocalDateTime.Resolve(),
                  DateTimeCentral = instant.InZone(zones["America/Chicago"]).LocalDateTime.Resolve(),
                  DateTimeEastern = instant.InZone(zones["America/New_York"]).LocalDateTime.Resolve(),
              };
        StoreAllFields(FieldStorage.Yes);
    }
}
```

In the above example, we first use the `.AsInstant()` method to ensure that the property is treated as an `Instant`.  Then we later use the `.Resolve()` method to translate the output of our conversion from a `LocalDateTime` back to a `DateTime` that RavenDB can work with.

Both of these extension methods, and others you may need, are found in the `NodaTimeField` class.  You can gain access to them by importing the following namespace:

```csharp
using Raven.Client.Indexes;
```