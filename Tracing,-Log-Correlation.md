If you need, you can write your own implementation for tracing / log correlation.\
As a good point to start you may take a look at class `...logging.simpleTrace.SimpleTraceContext`.

# Define class and bean name
Your trace implementation must implement interface `...logging.TraceContext` and decalred to be a named component.\
The name you provide the component must then be configured in the master configuration file, section `traceProfile`, attribute `type`.\
Example:
```java
@Component("myTrace")
public class MyTraceContext implements TraceContext {...}
```

would require this configuration:
```yaml
traceProfile:
  type: myTrace
  ...
```

## Implement methods
