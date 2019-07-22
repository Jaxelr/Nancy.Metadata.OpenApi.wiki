For each endpoint operation we document using the metadata API we can attach a response model that will enforce what type of parsing the client should expect from the API. 

The following is a sample usage:

```C#
public class SampleMetadataModule : MetadataModule<OpenApiRouteMetadata>
{
    public SampleMetadataModule()
    {
        Describe["Hello"] = desc => new OpenApiRouteMetadata(desc)
            .With(i => i.WithSummary("Example")
                        .WithDescription("This is a simple request", "Sample")
                        .WithResponseModel("200", typeof(SimpleResponseModel), "Sample response")); 
                        //Above line contains the example
    }
}
```

| Parameter| Definition | Type | Required | 
| :---: | :---- | :---- | :----: | 
| statusCode | the http status code associated with the model | string| true |
| modelType | The type of the parameter to add | Type | true |
| description | A description of the response model | string | false |
| required | Indicates if the parameter is required or optional, defaults to require | bool | false | 

Alternatively, for simple response operations we can describe using just a model for the default http response of 200:

```C#
public class SampleMetadataModule : MetadataModule<OpenApiRouteMetadata>
{
    public SampleMetadataModule()
    {
        Describe["Hello"] = desc => new OpenApiRouteMetadata(desc)
            .With(i => i.WithSummary("Example")
                        .WithDescription("This is a simple request", "Sample")
                        .WithDefaultResponse(typeof(SimpleResponseModel))); 
                        //Above line contains the example
    }
}
```

For further information, check the samples included.