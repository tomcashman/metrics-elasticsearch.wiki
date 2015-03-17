If using the HTTP API, any version of Elasticsearch that supports the [Bulk API](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/docs-bulk.html) will report fine using any version of metrics-elasticsearch.
 
However, if using the Transport API, please note that metrics-elasticsearch uses a specific version of Elasticsearch noted in the table below.

| metrics-elasticsearch  | dropwizard metrics | elasticsearch |
| ------------- | ------------- | ------------- |
| 1.0.0  | 3.1.0  | 1.2.4  |
| 1.0.1  | 3.1.1  | 1.2.4  |
| 1.1.0  | 3.1.1  | 1.3.9  |