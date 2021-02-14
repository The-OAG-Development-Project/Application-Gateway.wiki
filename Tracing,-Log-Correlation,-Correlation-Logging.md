OAG comes with a set of Tracing implementations. A unique trace id is applied to each request reaching OAG. ANd OAG can be configured if it should accept passed in trace id's from the caller (which we usually do not recommend).

Currently OAG ships with these implementations of tracing:
* `w3cTrace`: The default implementation used by OAG is compliant with the [W3C Trace Context specification](https://w3c.github.io/trace-context/).
* `simpleTrace`: An implementation using a simple UUID as unique trace id.....
* `noTrace`: An implementation disabling all tracing functionality (which we do not recommend).

