Turns out not everyone wants the same thing at the same time in the same flavour. Consequently, CSF has quite a few configuration parameters. Fortunately, yours truly has chosen excellent default values which you will, in a likelihood, be very happy with. On the other hand, if you need an override, here's the full reference of configurable properties and their current defaults.

And as always, need a new one ? dispute the default value ? [File a ticket !](https://github.com/nickman/tsdb-csf/issues)

### CSF Configuration Properties

| Property Name | Default Value | Description | 
| -------------------- | ------------- | -------------------------------------------------------- |
| tsdb.heartbeat.metric | heartbeat | The metric prefix for the hearbeat metric. |
| tsdb.heartbeat.period | 5 | The frequency of the heartbeat mertric transmission in seconds. |
| tsdb.heartbeat.value | 100 | The value of the heartbeat metric assuming everything is A-OK. |
| tsdb.http.batch.size | 100 | The maximum number of metrics to send in one http call. |
| tsdb.http.check.method | GET | The HTTP method to use when checking connectivity to the OpenTSDB endpoint. OpenTSDB does not support HEAD, but Bosun does. |
| tsdb.http.check.path | /api/version | The query path to append to the HTTP endpoint for a connectivitry check. |
| tsdb.http.check.period | 5 | The frequency of the connectivity check in seconds. |
| tsdb.http.compression.enabled | true | Indicates if the HTTP payload should be gzipped when submitted |
| tsdb.http.connection.pooling | true | Use KeepAlive=true onb http connections |
| tsdb.http.connection.proxy | "" | The URL of the proxy server to connect to the OpenTSDB endpoint through |
| tsdb.http.connection.proxy.user | "" | The HTTP proxy user name |
| tsdb.http.connection.proxy.pw | "" | The HTTP proxy password |
| tsdb.http.connection.retry | 5 | The reconnect attempt frequency when CSF is disconnected from OpenTSDB in seconds. |
| tsdb.http.connection.timeout | 5000 | The HTTP connection timeout in ms. |
| tsdb.http.max.flushes | 8 | The maximum number of concurrent metric flushes allowed when CSF is flushing stored metrics after reconnecting. (eyeball your thread pool size when setting this) |
| tsdb.http.offline.maxsize | 2048000 | The maximum size of offline metric store files in bytes. |
| tsdb.http.request.retries | 2 | The maximum number of retries when posting metrics before the metrics are stored to disk. |
| tsdb.http.request.retries.delay | 2000 | The delay between metric post retries in ms. |
| tsdb.http.request.timeout | 1500 | The metric post request timeout in ms. |
| tsdb.http.tsdb.url | http://localhost:4242 | The HTTP endpoint metrics should be posted to. |
| tsdb.id.app | None | System property override for the **app** tag value |
| tsdb.id.host | None | System property override for the **host** tag value |
| tsdb.logging.dir | ${user.home}/.tsdb-metrics | The offline storage root directory |
| tsdb.reg.mapsize | 32 | The standard OpenTsdbMetricRegistry metric map size |
| tsdb.response.handler | ERRORS | Defines how CSF handles responses from OpenTSDB after metric posts. Options are **NOTHING** (fire-n-forget), **COUNTS** (tracks success and fail counts) and **ERRORS** which tracks **COUNTS** and processes bad metric names in order to suppress them. |
| tsdb.response.handler.badlevel | INFO | The level at which bad metric instances should be logged |
| tsdb.scheduler.size.ticks | 500 | The CSF event scheduler tick size in ms. |
| tsdb.scheduler.size.wheel | 7200 | The CSF event scheduler wheel size |
| tsdb.tags.extra | None | Optional extra tags to be added to all submitted metrics from this instance. Format is ```key1=val1,key2=val2,keyn=valn``` |
| tsdb.threadpool.qsize | 1024 | The CSF async task thread pool submission queue size |
| tsdb.threadpool.size | 18 | The CSF async task thread pool size |
| tsdb.time.seconds | true | True to report auto-assigned timestamps in seconds, false for milliseconds |
