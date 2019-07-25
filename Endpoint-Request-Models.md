Each endpoint can optionally have a defined request model, which is define as part of a component on the openapi spec.

To define a request model on the endpoint the usage is the following:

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

**Note:** Get requests dont include a request model since the GET implies no body. This is describes as part of the HTTP standard.

the method definition contains the following parameters:

| Parameter| Definition | Type | Required | 
| :---: | :---- | :---- | :----: | 
| requestType | The type of the parameter to add | Type | true |
| description | A description of the request model | string | false |
| required | Indicates if the model is required or optional, defaults to require | bool | false | 

For further information, check the samples included as part of the solution.