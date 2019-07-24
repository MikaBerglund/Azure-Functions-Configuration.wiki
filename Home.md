Azure Functions Configuration
=============================

This tutorial shows how you can leverage [instance methods](https://github.com/Azure/azure-functions-host/releases/tag/v2.0.12265) in [Azure Functions](https://functions.azure.com/) to implement your configuration information as service classes with [dependency injection](https://docs.microsoft.com/en-us/azure/azure-functions/functions-dotnet-dependency-injection). Be sure also to check out my previous tutorial about [dependency injection in Azure Functions](https://github.com/MikaBerglund/Azure-Functions-with-DI).

This sample is built for [version 2 of the Azure Functions](https://azure.microsoft.com/en-us/blog/introducing-azure-functions-2-0/) runtime.


Steps in Brief
==============
The list below provides a compact list that you can use if you just want to get things going. The navigation on the side provides links to all documentation.

1. [Create new Azure Functions project](Create-Project)
2. [Create configuration classes](Configuration-Classes)
3. [Add configuration for local debugging](Local-Configuration)
4. [Create Startup class](Startup-Class)
5. [Add configuration classes as services](Add-Services)
6. [Create function classes with Dependency Injection](Create-Function-Classes)