The basic document can be generated using the inheritance of the OpenApiDocsModuleBase:

```C#
using Nancy.Metadata.OpenApi.Model;
using Nancy.Metadata.OpenApi.Modules;

public class DocsModule : OpenApiDocsModuleBase
{
    public static Server Server => 
        new Server()
        {
            Description = "My Description",
            Url = "http://localhost:5000/"
        };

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
        "/docs/openapi.json",
        "My API ",           
        "v1.0",              
        host: Server,
        tags: Tags)
    {
    }
}
```

The constructor can be modified to add information relevant to the API, like so:

```C#
        public DocsModule(IRouteCacheProvider routeCacheProvider) :
            base(routeCacheProvider,
                "/api/docs/openapi.json",
                "Sample API documentation",
                "v1.0",
                host: Server,
                tags: Tag)
        {
            //Optional Contact information.
            WithContact("Contact Information", "myemail@email.com", "https://jaxelr.github.io");

            //Optional License information.
            WithLicense("MIT", "https://opensource.org/licenses/MIT");

            //Optional External Document Information.
            WithExternalDocument("This is an external doc", "https://jaxelr.github.io");
        }
```

The available information to be added includes:

* License info
* Contact Info
* Any External Doc (can be a detailed spec, tutorial or any external doc