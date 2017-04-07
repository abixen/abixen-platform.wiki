# Monitoring components running on Docker
All metrics for Abixen Platform components runnins as docker containers (see [[Running Abixen Platform on Docker]]) are exposed with [Jolokia](http://jolokia.org) and fetched from there using [Telegraf](https://influxdata.com/telegraf-correlate-log-metrics-data-performance-bottlenecks/). They are sent to [InfluxDB](https://influxdata.com/) and are accessible on [Grafana](https://grafana.net) dashboards from which you can observe general performance and statistics.

## Launching
All monitoring components run as docker containers defined in [monitoring/](https://github.com/abixen/abixen-platform/tree/master/docker/monitoring/) directory.
To run it you need to launch them using docker-compose:

```
cd monitoring
docker-compose up -d
```

## Using
After all monitoring components are up you can open Grafana interface from [http://localhost:3000](http://localhost:3000). Select **Abixen platform** from a list of dashboards from upper left menu.

![Grafana menu selector](https://github.com/abixen/abixen-platform/blob/master/documentation-image/abixen-platform-grafana-1.png)

You should be able to see metrics similar to these below. 

![Grafana abixen metrics](https://github.com/abixen/abixen-platform/blob/master/documentation-image/abixen-platform-grafana-2.png)

![Grafana abixen metrics](https://github.com/abixen/abixen-platform/blob/master/documentation-image/abixen-platform-grafana-4.png)

![Grafana abixen metrics](https://github.com/abixen/abixen-platform/blob/master/documentation-image/abixen-platform-grafana-5.png)

There are currently the following available:
  * Heap memory statistics usage for particular component chosen from list
  * Garbage collector statistics for particular component chosen from list
  * Non-Heap summary usage for all components
  * Heap summary usage (commited and used) for all components
  * Information on number of running instances

