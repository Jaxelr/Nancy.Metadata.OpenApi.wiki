# Constructor Usage

Define a document module must that will be the uri where the service will expose the metadata information. This definition is currently returned as a json object.

```C#
using Nancy.Metadata.OpenApi.Model;
using Nancy.Metadata.OpenApi.Modules;

public class DocsModule : OpenApiDocsModuleBase 
{
    //Could be an array of Servers.
    public static Server Server 
        => new Server() { Description = "My Descripton", Url = "http://localhost:5000/" };

    public static string[] Tags => new string[] { "sample", "openapi" };
    
    public DocsModule(IRouteCacheProvider routeCacheProvider) :
        base(routeCacheProvider,
        "/api/docs/openapi.json",       //Document location path
        "My API ",                      //Api Title 
        "v1.0",                         //Version of the Api
        Server,
        "/api",                         //Base url
        Tags)                           //Document Tags
    {
    }
}
```

The inheritance from the `OpenApiDocsModuleBase` is done to access the documentation on the url provided. These are the definitions of the constructor params:

| Parameter | Definition | Required | 
| --- | ---- | --- |
| RouteCacheProvider | The Nancy routing mechanism (used to add the doc location path) | true |
| DocsLocation | relative path (from the root of the service) where the documentation will reside | true |
| Title | Title for the service | true |
| ApiVersion | The Version of the api as published (this is a string for info purposes) | true |
| TermsOfService | A url referring to any TOS that the service needs in order to be used | false |
| Host/s | An object representing the url/environment of the plausible endpoints of the service | false | 
| Tags | Tags pertinent to the service | false |

## Adding Modules

In order to assign the information relevant to the Nancy methods/endpoints we have to describe them using the metadata module.

Lets consider the following Nancy module created on an assembly:

```C#
using Nancy;

public class SampleModule : NancyModule
{
    public SampleModule()
    {
        Get("/hello", r => HelloWorld(), name: "Hello");
    }

    private Response HelloWorld()
    {
        var response = new SimpleResponseModel
        {
            Hello = "Hello World!"
        };

        return Response.AsJson(response);
    }
}

public class SimpleResponseModel
{
    public string Hello { get; set; }
}
```

In order to add information to the document, based on this module, we must define a Metadata Module which contains the relevant description, like so:

```C#
using Nancy.Metadata.Modules;
using Nancy.Metadata.OpenApi.Core;
using Nancy.Metadata.OpenApi.Fluent;

public class MyMetadataModule : MetadataModule<OpenApiRouteMetadata>
{
    public MyMetadataModule()
    {
        Describe["Hello"] = desc => new OpenApiRouteMetadata(desc)
            .With(i => i.WithResponseModel("200", typeof(SimpleResponseModel), "Sample response")
                        .WithSummary("Simple GET example"));
    }
}
```