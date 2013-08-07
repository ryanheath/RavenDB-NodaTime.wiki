Noda Time support for RavenDB
=============================

This is a custom extension for RavenDB.  

It allows you to use data types from [Noda Time](http://www.nodatime.org), such as `Instant`, `LocalDateTime`, and others.
Specifically, it enables you to use these types directly in your domain entities, which get serialized into RavenDB documents.

The current release requires RavenDB version 2.5.2666 or higher, however **version 2.5.2671 or higher is recommended** due to a couple of issues that were resolve in that build and the previous one.

Please review the detailed documentation, as linked on the right-hand sidebar of this wiki.