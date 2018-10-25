Prometheus stores data in flat files, which are compacted every two hours. On average, every sample takes 1-2 bytes (https://prometheus.io/docs/prometheus/latest/storage/#operational-aspects), and the following formula helps plan storage capacity for Prometheus:
```
needed_disk_space = retention_time_seconds * ingested_samples_per_second * bytes_per_sample
```

The default retention period is 15 days. 

## Calculations for storing all pod level metrics in Kubernetes

For example, if we are interested in storing all pod metrics in a Kubernetes cluster that runs ten pods, in which each has an average of two containers. For each pod, metrics about individual containers are being recorded. There are forty-six such metrics. By default, Prometheus crawls samples every minute.

Therefore, the required disk capacity to store all pod metrics for a fifteen day period is:

```
Retention Period in seconds = 12,960,000 (15 days)
Ingested Samples per second = 0.77 (46 time series / 60)
Bytes per sample = 2
Total Containers = 20 (10 pods * 2 containers)

Required Disk Space for Pod metrics = 19 MB
```

To optimise storage for Prometheus, two strategies can be adopted:
1. Decrease number of time series being scraped.
2. Reduce sampling rate.

Decreasing the number of time series being scraped is recommended, as, for instance, of the 46 container level metrics being recorded, only three are actually used currently in the Kubernetes plugin in Stratos. The same is probably true for CF Metrics.

