For the define endpoints like the ones, for example, described as part of the [basic Api usage](https://github.com/Jaxelr/Nancy.Metadata.OpenApi/wiki/Basic-Usage) we can add the option of Request Parameters. The usage is as follows:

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

the method contains the following parameters:

| Parameter| Definition | Type | Required | 
| :---: | :---- | :---- | :----: | 
| name | The name of the parameter to add | string | true | 
| type | The type of the parameter to add | Type | true |
| required | Indicates if the parameter is required or optional, defaults to require | bool | false | 
| description | A description of the request parameter | string | false |
| loc | An enumerate with the plausible locations of the parameter (Path, Header, Query, Cookie), defaults to Path | enum | false |
| deprecated | A flag to indicate if the parameter is now deprecated, defaults to false| bool | false |

For further information, check the samples included.