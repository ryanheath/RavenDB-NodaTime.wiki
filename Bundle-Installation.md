While most of the Noda Time functionality is provided by the `Raven.Client.NodaTime` assembly, you may find that you want to use some of Noda Time's functionality from within a static index definition  (See [[Indexing and Querying]]).  In order to do so, Noda Time also needs to be recognized by the RavenDB Server.  This is accomplished using a server-side bundle.

**NOTE:** If you do not plan to use Noda Time *functionality* in a static index definition, there is no advantage to installing this bundle.  The client will work just fine without it.

### Nuget Installation

If you are running RavenDB in embedded mode, the easiest way to install this library is with [NuGet](https://www.nuget.org/).

Using the Package Manager Console in visual studio:

    PM> Install-Package RavenDB.Bundles.NodaTime

Or simply find the [RavenDB.Bundles.NodaTime](https://www.nuget.org/packages/RavenDB.Bundles.NodaTime) package in the NuGet Package Manager GUI and add it to your project.

Then continue with the instructions for configuration at the bottom of this page.

### Manual Installation

If you are running RavenDB in server mode, then you will need to install the bundle manually.

- Download the release from [here](https://github.com/mj1856/RavenDB-NodaTime/releases).
- Extract the zip file, and copy from the `Server` directory.
- Copy `Raven.Bundles.NodaTime.dll` to your RavenDB `plugins` folder.
- Also copy `NodaTime.dll` from your project to the RavenDB `plugins` folder.
- If you are running Noda Time 1.3.0, then you are all set.  If you are running a different version, you may need to add a binding redirect to the `Raven.Server.exe.config` file, such as the following:

```xml
      <dependentAssembly>
        <assemblyIdentity name="NodaTime" publicKeyToken="4226afe0d9b296d1" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-1.3.1.0" newVersion="1.3.1.0" />
      </dependentAssembly>
```

Put it inside the `/configuration/runtime/assemblyBinding` node.  For example, if you've not made any other changes to `Raven.Server.exe.config` then the entire file should look like this:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <appSettings>
    <add key="Raven/Port" value="*"/>
    <add key="Raven/DataDir" value="~\Database\System"/>
    <add key="Raven/AnonymousAccess" value="Admin"/>
  </appSettings>
  <runtime>
    <loadFromRemoteSources enabled="true"/>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <probing privatePath="Analyzers;Plugins"/>
      <dependentAssembly>
        <assemblyIdentity name="NodaTime" publicKeyToken="4226afe0d9b296d1" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-1.3.1.0" newVersion="1.3.1.0" />
      </dependentAssembly>
    </assemblyBinding>
  </runtime>
</configuration>
```

### Configuration

If you are running RavenDB in server mode, there is no additional configuration.  This bundle does not perform any direct action on your documents, so it does not need to be registered in any way.

If you are running RavenDB in embedded mode, you will need to add a reference to the bundle in your assembly catalog:
```csharp
configuration.Catalog.Catalogs.Add(
        new AssemblyCatalog(typeof(NodaTimeCompilationExtension).Assembly)
        );
```