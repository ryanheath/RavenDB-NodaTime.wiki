One of the main benefits of using this library is that you can do away with the BCL date and time types (`DateTime`, `DateTimeOffset` and `TimeSpan`) and just use Noda Time types directly in your domain entities.

### Advantages
- You are no longer impacted by `DateTime.Kind` behavioral variations.
- Your data cannot be accidentally impacted by the time zone of the server.
- Noda Time adds clarity to your domain.  Your data cannot be misinterpreted.
- When you use need just a calendar date without a time, you can use a `LocalDate` and it gets stored as just `"2013-12-31"` (for example).
 - Without Noda Time, you would have to use a `DateTime` with `Unspecified` kind with the time at midnight, such as `"2013-12-31T00:00:00.0000000"`.
 - Not only is this a waste of space, but it could be misinterpreted to actually mean "midnight" instead of just "any time on this date".
 - In fact, there are certain time zones where midnight does not exist on the day DST starts, [such as in Brazil](http://www.timeanddate.com/worldclock/clockchange.html?n=45).
- When you need just a time without a date, you can use a `LocalTime`.
 - While the BCL offers the `TimeSpan` class, that is intended to represent a *duration* of time.
 - For example, a value representing "3 days and 20 hours" can be stored in a `TimeSpan`, but would be inappropriate if you're talking about the time of day!  `LocalTime` is much more appropriate.
- If you do need a duration, Noda Time has a separate `Duration` type for storing a precise elapsed amount of time.
- It also has a separate `Period` type which is *calendar-based*.  It stores values such as "4 years, 3 months, and 2 weeks", and uses standardized [ISO8601 formatting](http://en.wikipedia.org/wiki/ISO_8601#Durations) such as `"P4Y3M2W"`.  There is no equivalent in the .Net BCL.

### Disadvantages
- You will have to take a dependency on `NodaTime.dll` from your domain classes.
- You will need to take the time to learn the Noda Time API.
- You may need to convince others in your organization why this is important.  These articles may help:
 - [What's Wrong with DateTime Anyway? by Jon Skeet](http://noda-time.blogspot.com/2011/08/what-wrong-with-datetime-anyway.html)
 - [The Case Against DateTime.Now, by Matt Johnson](http://codeofmatt.com/2013/04/25/the-case-against-datetime-now/)
 - [The Working Programmer (MSDN Magazine article), by Ted Neward](http://msdn.microsoft.com/en-us/magazine/jj991981.aspx)