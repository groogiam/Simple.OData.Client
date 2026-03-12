# Welcome to the Simple.OData.Client

<p align="center">
<a href="https://www.nuget.org/packages/Groogiam.Simple.OData.Client/"><img src="https://img.shields.io/nuget/v/Groogiam.Simple.OData.Client.svg" alt="current release"><img src="https://img.shields.io/nuget/dt/Groogiam.Simple.OData.Client.svg" alt="downloads" />
</a>
</p>

## NOTICE:

This project is not actively maintained anymore.  Alternatives you may wish to consider:
* [Microsoft.OData.Client](https://www.nuget.org/packages/Microsoft.OData.Client) ([GitHub](https://github.com/OData/odata.net)) - Microsoft's official OData client library
* [PanoramicData.OData.Client](https://www.nuget.org/packages/PanoramicData.OData.Client) ([GitHub](https://github.com/panoramicdata/PanoramicData.OData.Client)) - This project's spiritual successor, written by Simple.OData.Client contributors and following the same principles.

## Introduction

Simple.OData.Client is a multi-platform OData client library supporting the current .NET LTS and STS releases. The adapter provides a great alternative to the WCF Data Services client. It does not require generation of context or entity classes and fits the RESTful nature of OData services.

[Getting started with Simple.OData.Client](https://github.com/object/Simple.OData.Client/wiki/Getting-started-with-Simple.OData.Client)  
[Simple.OData.Client basic API](https://github.com/object/Simple.OData.Client/wiki/Simple.OData.Client-basic-API)  
[Simple.OData.Client fluent API](https://github.com/object/Simple.OData.Client/wiki/Simple.OData.Client-fluent-API)  
[Retrieving data](https://github.com/object/Simple.OData.Client/wiki/Retrieving-data)  
[Modifying data](https://github.com/object/Simple.OData.Client/wiki/Modifying-data)  
[Request authentication and interception](https://github.com/object/Simple.OData.Client/wiki/Request-authentication-and-interception)   
[Advanced OData tutorial](https://github.com/object/Simple.OData.Client/wiki/Advanced-OData-tutorial)   
[Using Simple.OData.Client with Xamarin iOS and Android mobile apps](https://github.com/object/Simple.OData.Client/wiki/Using-Simple.OData.Client-with-Xamarin-iOS-and-Android-mobile-apps)   


Further information can be found on the [wiki](https://github.com/object/Simple.OData.Client/wiki).

## Ecosystem

| Project | Status | Description |
|---------|--------|-------------|
| [simple-odata-client]        | ![simple-odata-client-status] | Combined Package that can work with OData feeds that implement both V1-3 and V4 OData Protocol
| [simple-odata-v3-client]        | ![simple-odata-v3-client-status] | Smaller footprint client supporting only OData feeds V1-3
| [simple-odata-v4-client]       | ![simple-odata-v4-client-status] | Smaller footprint client supporting only OData feeds V4

[simple-odata-client]: https://www.nuget.org/packages/Groogiam.Simple.OData.Client/
[simple-odata-v3-client]: https://www.nuget.org/packages/Groogiam.Simple.OData.v3.Client/
[simple-odata-v4-client]: https://www.nuget.org/packages/Groogiam.Simple.OData.v4.Client/

[simple-odata-client-status]: https://img.shields.io/nuget/v/Groogiam.Simple.OData.Client.svg
[simple-odata-v3-client-status]: https://img.shields.io/nuget/v/Groogiam.Simple.OData.v3.Client.svg
[simple-odata-v4-client-status]: https://img.shields.io/nuget/v/Groogiam.Simple.OData.v4.Client.svg


## Contributors

Thank you to all the people who have contributed to the project.

<a href="https://github.com/object/Simple.OData.Client/graphs/contributors">Source code Contributors</a>

## License
<a href="http://opensource.org/licenses/MIT">MIT-licensed</a>.

## Building For Release

```powershell
dotnet build "src/Simple.OData.Client.sln" -c Release /p:ContinuousIntegrationBuild=true /p:Version="1.0.0"
dotnet pack "src/Simple.OData.Client.sln" -c Release --output ./packages /p:ContinuousIntegrationBuild=true /p:Version="1.0.0"
```

Replace `1.0.0` with the version you want to release.

Please create a tag with the release version number after uploading packages to `NuGet.org`.
