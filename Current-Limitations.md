This is a client-side extension only. **It does not operate within the RavenDB server context.**

### Indexes
- You can use most Noda Time types in index definitions, but they will be treated as their non-Noda equivalents when RavenDB executes the index.
  - An `Instant` will be treated as if it were a `DateTime` with `Utc` kind.
  - `LocalDateTime` and `LocalDate` types will be treated as if they were a `DateTime` with `Unspecified` kind.
  - `LocalTime`, `Duration`, and `Offset` will be treated as if they were a `TimeSpan`.
- This means that you cannot execute any methods or traverse any properties of Noda Time types from within the index.

### Time Zone Conversions
Because it's not available on the Server, you cannot use the Noda Time `DateTimeZone` class in an index.  However, you *can* use the BCL `TimeZoneInfo` class if necessary.  For example:

```csharp
Map = salesOrders =>
    from salesOrder in salesOrders
    select new {
        Date = TimeZoneInfo.ConvertTimeBySystemTimeZoneId(salesOrder.OrderPlacedUTC,
                                                          "Eastern Standard Time").Date,
        Total = salesOrder.Total
    }
```

Of course, you will need to convert any TZDB zones to BCL zones. See how to do this [in this post on StackOverFlow](http://stackoverflow.com/q/17348807/634824).

### Server-Side Bundle

Work is in-progress to add a server-side bundle as a companion to this library, which would alleviate these limitations.