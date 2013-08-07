### Nuget Installation

The easiest way to install this library is with [NuGet](https://www.nuget.org/).

Using the Package Manager Console in visual studio:

    PM> Install-Package RavenDB.Client.NodaTime

Or simply find the [RavenDB.Client.NodaTime](https://www.nuget.org/packages/RavenDB.Client.NodaTime) package in the NuGet Package Manager GUI and add it to your project.

### Manual Installation

- Download the release from [here](https://github.com/mj1856/RavenDB-NodaTime/releases).
- Extract the zip file, and copy from either the `Net40\Client` directory or the `Net45\Client` directory, depending on which version of the .Net Framework you are using.
- Add a reference to the `.dll` file in your project in Visual Studio.
- The `.dll` is required to be deployed with your application.
- The `.xml` and `.pdb` files will support Intellisense and debugging during development.
- Be sure that you are also referencing the Noda Time and RavenDB assemblies.

### Configuration

First, import the following namespaces:

```csharp
using NodaTime;
using Raven.Client.NodaTime;
```

Now add a single line to your code, right after the RavenDB initialization call.

```csharp
documentStore.Initialize();            // you should already have this
documentStore.ConfigureForNodaTime();  // add this single line
```

You can now use Noda Time types and they should be understood by the RavenDB client.