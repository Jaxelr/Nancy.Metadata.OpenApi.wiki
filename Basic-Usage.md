Define a document module must that will be the uri where the service will expose the metadata information. This definition is currently returned as a json object.

```C#
using Nancy.Metadata.OpenApi.Model;
using Nancy.Metadata.OpenApi.Modules;

public class DocsModule : OpenApiDocsModuleBase
{
    //Could be an array of Servers.
    public static Server Server => 
        new Server()
        {
            Description = "My Description",
            Url = "http://localhost:5000/"
        };

    //Document Tags
    public static Tag[] Tag => 
        new Tag[] 
        { 
             new Tag() 
             { 
                 Name = "Sample", 
                 Description = "This Describes a Sample Tag Info Description" 
             }
         };

    public DocsModule(IRouteCacheProvider routeCacheProvider) :
        base(routeCacheProvider,
        "/docs/openapi.json",       //Document location path
        "My API ",                      //Api Title
        "v1.0",                         //Version of the Api
        host: Server,
        tags: Tags)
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

**On Tags:** It is worth nothing that Tags are useful for the convenience of organizing operations on cohesive models, and even though they are optional, i would recommend defining them even if all operations have the same tag name. 



## Adding Modules

In order to assign the information relevant to the Nancy methods/endpoints we have to describe them using the metadata module.

Lets consider the following Nancy module created on an assembly:

```C#
using Nancy;
using System.ComponentModel.DataAnnotations;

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
    [Required]
    public string Hello { get; set; }
}
```

In order to add information to the document, based on this module, we must define a Metadata Module which contains the relevant description, like so:

```C#
using Nancy.Metadata.Modules;
using Nancy.Metadata.OpenApi.Core;
using Nancy.Metadata.OpenApi.Fluent;

public class SampleMetadataModule : MetadataModule<OpenApiRouteMetadata>
{
    public SampleMetadataModule()
    {
        Describe["Hello"] = desc => new OpenApiRouteMetadata(desc)
            .With(i => i.WithResponseModel("200", 
                         typeof(SimpleResponseModel), 
                         "Sample response")
                        .WithSummary("Example")
                        .WithDescription("This is a simple request", "Sample"));
    }
}
```

Something to note here, the MetadataModule _*MUST*_ have the same name as the NancyModule plus the word Metadata, this is the convention nancy provides for associating each module to its metadata module.

Once this is wired up, the library will automatically pick up the information and generate it on the docs path we established above, similar to this:

```json
{
  "openapi": "3.0.0",
  "info": {
    "version": "v1.0",
    "title": "Sample API documentation"
  },
  "servers": [
    {
      "url": "http://localhost:19562/",
      "description": "My Description"
    }
  ],
  "paths": {
    "/hello": {
      "get": {
        "tags": [
          "Sample"
        ],
        "summary": "Simple GET example",
        "description": "This is a simple request",
        "responses": {
          "200": {
            "description": "Sample response",
            "schema": {
              "$ref": "#/components/schemas/Nancy.Metadata.OpenApi.DemoApplication.Model.SimpleResponseModel"
            }
          }
        },
        "operationId": "Hello"
      }
    }
  },
  "components": {
    "schemas": {
      "Nancy.Metadata.OpenApi.DemoApplication.Model.SimpleResponseModel": {
        "title": "Nancy.Metadata.OpenApi.DemoApplication.Model.SimpleResponseModel",
        "type": "object",
        "additionalProperties": false,
        "required": [
          "Hello"
        ],
        "properties": {
          "Hello": {
            "type": "string"
          }
        }
      }
    }
  },
  "tags": [
    {
      "name": "Sample",
      "description": "This Describes a Sample Tag Info Description"
    }
  ]
}
```