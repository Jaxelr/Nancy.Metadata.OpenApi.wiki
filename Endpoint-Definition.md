In order to attach the endpoints created using Nancy, we need to add a metadata class that will include the OpenApiRouteMetadata and pass the relevant information, as so:

```C#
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

Were we can provider detailed information to the client as part of the OpenApi standard, the following operations are allowed on the endpoint description information:


| Operation| Description |
| :---: | :---- |
| WithSummary | Adds a summary description of the endpoint, used as heading information |
| WithDescription | Adds a more detailed description of the endpoint purpose | 
| WithExternalDocumentation | Gives us the capability to add a url to an external webpage which could include more relevant information of the endpoint |
| IsDeprecated | Indicates deprecation for usability purposes | 

For further information, check the samples included as part of the solution.