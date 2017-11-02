Haystack UI can be configured to use one or more stores, each providing user interface for one subsystem in Haystack. Based on what subsystems you have available in your haystack cluster, you can configure corresponding stores and UI will adapt to show interfaces only for the configured subsystems.

Below is the list of subsystems and corresponding store options for them. Please note that only one store option can be enabled for a subsystem at a time. Also, traces subsystem is mandatory, all other subsystems are optional  -

## traces - 
* ### haystack store 
For searching and getting traces from haystack cluster use haystack store. It connects with haystack-trace-reader service over GRPC for fetching traces.

* ### zipkin store 
This is a bridge connector for zipkin store. If you have an existing zipkin cluster you can use haystack UI as a drop-in replacement for zipkin's UI. Here is a sample store config -

* ### stub store
Stub for trends search and get endpoints.

### trends -
* ### haystack store
For searching and getting traces from haystack cluster use haystack store. It connects with metrictank over REST for fetching trends.

* ### stub store
Stub for trends search and get endpoints.

### dependencies 
coming soon.