Haystack UI can be configured to use one or more stores, each providing user interface for one subsystem in Haystack. Based on what subsystems you have available in your haystack cluster, you can configure corresponding stores and UI will adapt to show interfaces only for the configured subsystems.

Below is the list of subsystems and corresponding store options for them. Please note that only one store option can be enabled for a subsystem at a time. Also, traces subsystem is mandatory, all other subsystems are optional.




## Traces
#### haystack store 
For searching and getting traces from haystack cluster use haystack store. It connects with haystack-trace-reader service over GRPC for fetching traces.

#### zipkin store 
This is a bridge connector for zipkin store. If you have an existing zipkin cluster you can use haystack UI as a drop-in replacement for zipkin's UI. Here is a sample store config -

```
stores: {
        traces: {
            storeName: 'zipkin',
            zipkinUrl: 'http://blackbox.prod-p.expedia.com/api/v1'
        }
```

#### stub store
Stub for trends search and get endpoints.




## Trends
#### haystack store
For searching and getting traces from haystack cluster use haystack store. It connects with metrictank over REST for fetching trends.

#### stub store
Stub for trends search and get endpoints.




## Dependencies 
coming soon.




# Example
Sample config pointing to stub for traces and trends 

```

    // data stores to connect to
    // this list defines subsystems for which UI should be enabled
    // traces store must be there in stores config
    stores: {
        traces: {
            // name of config store module to use for fetching traces data from downstream
            // Options (store) :
            //  - haystack - gets data from haystack query service
            //  - zipkin - bridge for using an existing zipkin api,
            //             zipkin store expects a zipkin config field specifying zipking api url,
            //             eg. zipkinUrl: 'http://<zipkin>/api/v1'}
            //  - stub - a stub used during development, will be removed in future
            storeName: 'stub'
        },
        trends: {
            // name of config store module to use for fetching trends data from downstream
            // Options :
            //  - stub      - a stub used during development, will be removed in future
            storeName: 'stub'
        }
    }
```