Configuration Classes
=====================

When you have your [*Azure Functions*](Create-Project) project created, one of the first things to do is to create classes that represent our application configuration information. This gives us strongly typed access to our configuration data.

> Please note that the classes described below do not have any special meaning. They just represent different types of configuration data that application typically use.

The table below outlines the configuration classes for our sample application.

|Class|Description|
|-----|-----------|
|[`AppSettingsRootConfig`](https://github.com/MikaBerglund/Azure-Functions-Configuration/blob/master/FunctionApplication/Configuration/AppSettingsRootConfig.cs)|The root class that represents all configuration data.|
|[`MyAppConfigSection`](https://github.com/MikaBerglund/Azure-Functions-Configuration/blob/master/FunctionApplication/Configuration/MyAppConfigSection.cs)|The configuration section that represents configuration data for our sample application.|
|[`SmtpConfigSection`](https://github.com/MikaBerglund/Azure-Functions-Configuration/blob/master/FunctionApplication/Configuration/SmtpConfigSection.cs)|The configuration section that is used to configure SMTP settings.|
|[`StorageContainerConfigSection`](https://github.com/MikaBerglund/Azure-Functions-Configuration/blob/master/FunctionApplication/Configuration/StorageContainerConfigSection.cs)|The configuration section that is used to configure information that represents a blob storage container.|

These classes all exist in the [`Configuration` namespace](https://github.com/MikaBerglund/Azure-Functions-Configuration/tree/master/FunctionApplication/Configuration).
