Each endpoint can optionally have a defined request model, which is define as part of a component on the openapi spec.

To define a request model on the endpoint the usage is the following (this example is based on the [basic Api usage wiki page](https://github.com/Jaxelr/Nancy.Metadata.OpenApi/wiki/Basic-Usage)):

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
                        .WithDescription("This is a simple request", "Sample")
                        .WithRequestModel(type: typeof(myPocoRequestModel))); 
                        //Above line added for usage example
    }
}
```

the method definition contains the following parameters:

| Parameter| Definition | Type | Required | 
| :---: | :---- | :---- | :----: | 
| requestType | The type of the parameter to add | Type | true |
| description | A description of the request model | string | false |
| required | Indicates if the model is required or optional, defaults to require | bool | false | 

For further information, check the samples included as part of the solution.