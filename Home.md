This library is an implementation of the [OpenApi 3.0 Specification](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.1.md) for usage with the [Nancy](https://github.com/NancyFx/Nancy) web framework. 

Considering the fact that Nancy version 2.0 is moving towards .net core, this library was implemented using the prerelease versions of Nancy (currently supporting Nancy 2.0.0-clinteastwood), with the hopes of tracking along the Nancy 2.0.0-dangermouse release and the subsequent releases. 

The dependencies of this library are as follows:

* [NancyFx](https://github.com/NancyFx/Nancy)
* [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json)
* [NJsonSchema](https://github.com/NJsonSchema/NJsonSchema)

Its worth considering that the current spec of OpenApi allows for the result structure to be returned using yaml or json, but json was preferred for this implementation since it comforts to Nancy ideally.

A [sample demo application](https://github.com/Jaxelr/Nancy.Metadata.OpenApi/tree/master/Nancy.Metadata.OpenApi.DemoApplication) exists.