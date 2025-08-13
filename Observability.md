# Logging

The configuration of the application logging is done in [SatisfactoryPlannerLogger](https://github.com/Bwaffles/SatisfactoryPlanner/tree/main/src/BuildingBlocks/Common/Instrumentation/SatisfactoryPlannerLogger.cs). We use `Serilog` to configure the logging because it has more features than the standard Microsoft logging. However, we use Microsoft Loggers throughout the application. The fact that we use Serilog at all should not be leaked. I made this decision mostly for the sake of consistency. Most libraries, frameworks etc. all use Microsoft Logging, so this gives me the least chance of having compatibility issues down the road.

## Getting a Logger

In most cases logging should be **injected** into the class using the `ILogger<TCategoryName>` interface in the constructor. There is some nuance here, as discussed in [this article](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging-library-authors). If the logging is being done in a library class, and the log is being passed into other classes then you would want to accept an `ILoggerFactory` instead so that each class can create its own logger of the correct type. If the library class doesn't pass the logger anywhere else, then you can just use the `ILogger<TCategoryName>` for simplicity.

There are some areas where we want to log prior to DI being configured, and in these cases we use static logging using methods on the SatisfactoryPlannerLogger class. Here's an example from the ConsoleApp that allows for early logging.

```c#
var loggerFactory = SatisfactoryPlannerLogger.GetLoggerFactory(Module.ConsoleApp);
var logger = loggerFactory.CreateLogger(typeof(ConsoleApp));
```

## Logging Properties

There are 3 properties/contexts/enrichments that we include in our logs to help categorize the log message.

**Module** 
  - The Module where the log originated and would be something like Api, Resources, Warehouses
  - Each Module will have its own logger set up with the right Module already configured when it's injected

**Context** 
  - The Context where the log originated and would be something like a Command, Startup, Shutdown
  - The Context can be adjusted on the fly for specific log messages using the `PushContext` method

**SourceContext** 
  - The name of the class where the log originated
  - This will be set automatically when injecting the `ILogger<CategoryName>` interface, or when using the `LoggerFactory.CreateLogger<CategoryName>` method

Some examples from the logs:

[ConsoleApp:Startup][Bootstrap]

[Api:Startup][Microsoft.Hosting.Lifetime]


# Links for further reading & implementation
https://microsoft.github.io/code-with-engineering-playbook/observability/

