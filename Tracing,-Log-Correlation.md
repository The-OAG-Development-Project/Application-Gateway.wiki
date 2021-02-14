In this section we explain how you can hook your own trace implementation into the trace subsystem.

If you need, you can write your own implementation for tracing / log correlation.\
As a good point to start you may take a look at class `...logging.simpleTrace.SimpleTraceContext`.

# Define class and bean name
Your trace implementation must implement interface `...logging.TraceContext` and decalred to be a named component.\
The name you provide for the component must then be configured in the master configuration file.\
Example:
```java
@Component("myTrace")
public class MyTraceContext implements TraceContext {...}
```
# Implement methods
Study the Javadoc of `...logging.TraceContext` to understand under what conditions the methods are invoked by OAG. Implement them accordingly.\
If you do not support some of the common configuration settings in the `traceProfile`:
* Return the value matching the intention of your implementation. E.g. if your implementation does not support upstream trace id communication, make sure you hardcode `return false;` in the `sendTraceResponse` method implementation.
* Document this in Javadoc of your class (recommended)

If you need the trace id created by your implementation in the log (as you most likely will), you will have to make it available to the log system by calling:
```java
MDC.put(MDC_CORRELATION_ID_KEY, <your-trace-id-here>);
```
This is usually done from within methods `establishNew` and `applyExistingTrace`.\
Make also sure that you clear the data when it is no longer required. This is usually done from within method `teardown`.
```java
MDC.remove(MDC_CORRELATION_ID_KEY);
```

# Configure your custom implementation to be used by OAG
The name you provided for the component must be configured in the master configuration file, section `traceProfile`, attribute `type` in order to be used by OAG.\
For the example provided above, the required configuration is:
```yaml
traceProfile:
  type: myTrace
  ...
```
# Test your implementation
Write tests to verify functionality of your trace implementation. Start OAG and verify your trace id is found in the log and sent to downstream and upstream systems as required.
