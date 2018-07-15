The metadata module for the endpoints defined can contain information pertinent to Authentication, which can be easily added by using the fluent definition provided. These are the type of definitions supported:

| Authentication| Definition | Description | 
| --- | ---- | --- | 
| Basic | WithBasicAuthentication | Basic authentication with encoded header |
| Custom Api Key | WithApiKeyAuthentication| Custom authentication key on query, cookie or header |
| JWT Bearer| WithBearerAuthentication | Json web token |
| OAuth2 | WithOAuth2Authentication | OAuth2 authentication implementation |
| OpenId Connect| WithOpenIdConnectAuthentication| Open ID Connect standard implementation |

As an example of the usage, consider the following Nancy module using basic authentication as the sample module:

```c#
public class RootModule : NancyModule
{
    public RootModule() : base("/api")
    {
        this.RequiresAuthentication();

        Get("/hello", r => HelloWorld(), name: "HelloAuth");
    }

    private Response HelloWorld() => 
       Response.AsJson(new SimpleResponseModel { Hello = "Hello Auth!" });
}

//Requires Authentication needs a bit of plumbing to be defined, 
//included here for reference, don't do this on a real app.

public class Bootstrapper : DefaultNancyBootstrapper
{
    protected override void ApplicationStartup(TinyIoCContainer container, IPipelines pipelines)
    {
        base.ApplicationStartup(container, pipelines);

        pipelines.EnableBasicAuthentication(new BasicAuthenticationConfiguration(
            container.Resolve<IUserValidator>(), "MyRealm"));
    }
}

public class UserValidator : IUserValidator
{
    public UserValidator()
    {
    }

    public ClaimsPrincipal Validate(string username, string password)
    {
        if (username == "user" && password == "pass")
        {
            return new ClaimsPrincipal(new GenericIdentity(username));
        }

        // Not recognised => anonymous.
        return null;
    }
}
```

For more information concerning Nancy Authentication, check out [Nancy's wiki](https://github.com/NancyFx/Nancy/wiki/Authentication-overview)

## Basic Authentication

In order to add basic authentication (Authorization Header with encoded user and pass) we simply add the .WithBasicAuthentication() clause to our endpoint.

``` c#
public class RootMetadataModule : MetadataModule<OpenApiRouteMetadata>
{
    public RootMetadataModule()
    {
        Describe["HelloAuth"] = desc => new OpenApiRouteMetadata(desc)
            .With(i => i.WithResponseModel("200", typeof(SimpleResponseModel), "Sample response")
                        .WithDescription("This is an authenticated sample", "Sample")
                        .WithSummary("Simple Auth GET example")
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

"/api/hello": {
  "get": {
    "tags": [
      "Sample"
    ],
    "summary": "Simple Auth GET example",
    "description": "This is an authenticated sample",
    "responses": {
      "200": {
        "description": "Sample response",
        "schema": {
          "$ref": "#/components/schemas/SimpleResponseModel"
        }
      }
    },
    "operationId": "HelloAuth",
    "security": [
      {
        "basic": []
      }
    ]
```

## Other Authentications

Considering our HelloAuth module, in order to use other types of authentications it is as similar as our previous example, defining the require authentication on the metadata:

``` c#
public class RootMetadataModule : MetadataModule<OpenApiRouteMetadata>
{
    public RootMetadataModule()
    {
        Describe["HelloAuth"] = desc => new OpenApiRouteMetadata(desc)
            .With(i => i.WithResponseModel("200", typeof(SimpleResponseModel), "Sample response")
                        .WithDescription("This is an authenticated sample", "Sample")
                        .WithSummary("Simple Auth GET example")
                        .WithApiKeyAuthentication("CustomHeader", "header"));
    }
}
```