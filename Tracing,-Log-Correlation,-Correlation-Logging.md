OAG comes with a set of tracing implementations. A unique trace id is applied to each request reaching OAG.
OAG can be configured if it should accept passed in trace id's from the caller (which we usually do not recommend).

Currently OAG ships with these implementations of tracing:
* `w3cTrace`: The default implementation used by OAG is compliant with the [W3C Trace Context specification](https://w3c.github.io/trace-context/) and using the specified standard headers to communicate the trace id to downstream and upstream systems.
* `simpleTrace`: An implementation using a simple UUID as unique trace id and a default header of X-Correlation-Id to pass the trace id to downstream systems.
* `noTrace`: An implementation disabling all tracing functionality (which we do not recommend).


Example configuration as found in the main configuration file:
```yaml
traceProfile:
  forwardIncomingTrace: false
  maxLengthIncomingTrace: 254
  acceptAdditionalTraceInfo: false
  maxLengthAdditionalTraceInfo: 254
  sendTraceResponse: false
  type: w3cTrace
  traceImplSpecificSettings:
    traceImplSpecificParameter: "not used"
```

## Attributes of the configuration

### `traceProfile`
The section name where tracing / log correlation relevant configuration is specified.

### `forwardIncomingTrace`
Default: false.\
Possible values: true, false\
Defines if an incoming trace id from an upstream system should be used by OAG internally and forwarded to downstream systems.
We recommend to keep the default value. Especially when OAG is the entry point into a trust zone (i.e. sits at the trust boundary). False means, that OAG always creates a new unique trace id for every request received from upstream systems and sends this to downstream systems.

### `maxLengthIncomingTrace`
Default 254\
Possible values: 0..max Int\
Defines the maximum length that is accepted as an incoming (i.e. sent by upstream system) trace id. Should be as short as possible. Some trace implementations may ignore this value when for example it is specified how long the trace id can be.

### `acceptAdditionalTraceInfo`
Default: false\
Possible values: true, false\
Defines if secondary trace info provided by upstream systems should be accepted by OAG (potentially internally used) and sent to downstream systems.
We recommend to keep the default for the same reason as stated for `forwardIncomingTrace`. Some trace implementations may not support secondary trace information in which case this setting is ignored.

### `maxLengthAdditionalTraceInfo`
Default 254

Possible values: 0..max Int
Defines the maximum length that is accepted as incoming (i.e. sent by upstream system) additional trace info. Should be as short as possible. Some trace implementations may ignore this value when for example it is specified how long the additional trace info can be.

### `sendTraceResponse`
Default: false

Possible values: true, false

