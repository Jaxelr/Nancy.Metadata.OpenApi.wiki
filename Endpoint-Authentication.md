The metadata module can contain information pertinent to Authentication. It can be easily added by using the fluent definition:

```c#
    public class RootModule : NancyModule
    {
        public RootModule() : base("/api")
        {
            this.RequiresAuthentication();

            Get("/hello", r => HelloWorld(), name: "SimpleRequest");
        }

        private Response HelloWorld() => Response.AsJson(new SimpleResponseModel { Hello = "Hello World!" });
    }

    public class RootMetadataModule : MetadataModule<OpenApiRouteMetadata>
    {
        public RootMetadataModule()
        {
            Describe["SimpleRequest"] = desc => new OpenApiRouteMetadata(desc)
                .With(i => i.WithResponseModel("200", typeof(SimpleResponseModel), "Sample response")
                            .WithDescription("This is a simple request", "Sample")
                            .WithSummary("Simple GET example")
                            .WithBasicAuthentication()); //Authentication definition
        }
    }
```

This will result on the following openapi.json security scheme:

```json
    "securitySchemes": {
      "basic": {
        "type": "http",
        "description": "",
        "name": "basic",
        "scheme": "basic"
      }
    }
```

which will be associated to the operation:

```json
        "security": [
          {
            "basic": []
          }
        ]
```

The following security types are supported by the fluent endpoint definition:

| Authentication| Definition | Description | 
| --- | ---- | --- | 
| Basic | WithBasicAuthentication | Basic authentication with encoded header |
| Custom Api Key | WithApiKeyAuthentication| Custom authentication key on query, cookie or header |
| JWT Bearer| WithBearerAuthentication | Json web token |
| OAuth2 | WithOAuth2Authentication | OAuth2 authentication implementation |
| OpenId Connect| WithOpenIdConnectAuthentication| Open ID Connect standard implementation |

