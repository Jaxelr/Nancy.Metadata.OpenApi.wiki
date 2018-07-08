The basic openapi document is generated using the inheritance from the OpenApiDocsModuleBase (calling the base class implementation):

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

The constructor can be modified to add information relevant to the API, which is OpenApi standard, like the following example:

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
            WithContact("Contact Information", 
                        "myemail@email.com", 
                        "https://jaxelr.github.io");

            //Optional License information.
            WithLicense("MIT", "https://opensource.org/licenses/MIT");

            //Optional External Document Information.
            WithExternalDocument("This is an external doc", 
                                 "https://jaxelr.github.io");
        }
```

The available information to be added includes:

* License information
* Contact information
* Any External document (can be a detailed spec, tutorial or other)

These will result in the following chunk of json to be added on your doc file:

```json
{
  "openapi": "3.0.0",
  "info": {
    "version": "v1.0",
    "title": "Sample API documentation",
    "contact": {
      "name": "Contact Information",
      "url": "https://jaxelr.github.io",
      "email": "jaxelrojas@email.com"
    },
    "license": {
      "name": "MIT",
      "url": "https://opensource.org/licenses/MIT"
    }
  },
  "externalDocs": {
    "description": "This is an external doc",
    "url": "https://jaxelr.github.io"
  }
}
```