This library is an implementation of the [OpenApi Specification version 3.0](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.1.md) for usage with the [Nancy](https://github.com/NancyFx/Nancy) web framework. 

## Target

Currently works with Nancy 1.4.4 plus 2.0-clinteaswood.

## Dependencies

This library depends on:

* [NancyFx](https://github.com/NancyFx/Nancy)
* [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json)
* [NJsonSchema](https://github.com/NJsonSchema/NJsonSchema)

Its worth considering that the current spec of OpenApi allows for the result structure to be returned using yaml or json, but json was preferred for this implementation since it comforts to Nancy ideally with a json serializer included.

## Samples

Some sample demo applications exists, check under the [samples folder](https://github.com/Jaxelr/Nancy.Metadata.OpenApi/tree/master/samples).