This library is an implementation of the [OpenApi Specification version 3.0](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.2.md) for usage with the [Nancy](https://github.com/NancyFx/Nancy) web framework. 

## Target

Currently works with the latest stable of Nancy 1.4.4+, but is also compatible with the prerelease versions (including 2.0-clinteaswood)

## Installation

```powershell
PM> Install-Package Nancy.Metadata.OpenApi
```

This library uses the Nancy.Metadata.Module which can be installed via nuget:

```powershell
PM> Install-Package Nancy.Metadata.Modules 
```

## Dependencies

This library depends on:

* [NancyFx](https://github.com/NancyFx/Nancy)
* [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json)
* [NJsonSchema](https://github.com/NJsonSchema/NJsonSchema)

Its worth considering that the current spec of OpenApi allows for the result structure to be returned using yaml or json, but json was preferred for this implementation since Nancy includes by default a json serializer (Newtonsoft). 

## Samples

Some sample demo applications exists, refer to the [samples folder](https://github.com/Jaxelr/Nancy.Metadata.OpenApi/tree/master/samples).