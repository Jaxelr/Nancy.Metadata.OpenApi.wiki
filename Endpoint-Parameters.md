Endpoints like the ones, for example, described as part of the [basic Api usage](https://github.com/Jaxelr/Nancy.Metadata.OpenApi/wiki/Basic-Usage) can add Request Parameters. These are used to describe the plausible transportation of information on the different types of format that are included as part of an HTTP request. 

The usage of the definition is the following:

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
                        .WithRequestParameter("myparam", type: typeof(string))); 
                        //Above line added for usage example
    }
}
```

the method's definition contains the following parameters:

| Parameter| Definition | Type | Required | 
| :---: | :---- | :---- | :----: | 
| name | The name of the parameter to add | string | true | 
| type | The type of the parameter to add | Type | true |
| required | Indicates if the parameter is required or optional, defaults to require | bool | false | 
| description | A description of the request parameter | string | false |
| loc | An enumerate with the plausible locations of the parameter (Path, Header, Query, Cookie), defaults to Path | enum | false |
| deprecated | A flag to indicate if the parameter is now deprecated, defaults to false| bool | false |

For further information, check the samples included as part of the solution.