# C#

### 1: Addressing Garbage Collection for Unnecessary Log Calls

Nick Chapsas released a video regarding logger performance issues.

You are doing .NET logging wrong. Let's fix it ([link](https://www.youtube.com/watch?v=bnVfrd3lRv8))

```csharp
public void LogInformation(string messageTemplate, params obj?[] args);
public void LogInformation2<T0>(string messageTemplate, T0 arg0);

// BAD: When run 1 million times with log level warning, new arrays need 
// to be created for each call, which significantly impacts garbage collection.
logger.LogInformation("Hi {}", 0);

// GOOD: No array creation, no garbage collection issue
if (logger.IsLogLevelAtLeast(LogLevel.Info) {
  logger.LogInformation("Hi {}", 0);
}

// GOOD: LogInformation2 can implement the if check to prevent unnecessary memory allocations
logger.LogInformation2("Hi {}", 0);

// BAD: new strings need to be created each time
logger.LogInformation($"Hi {0}");
```

Takeaways

- avoid params arguments for log arguments
- use string templates over custom-built strings
- for custom-built loggers, use the if block trick mentioned above