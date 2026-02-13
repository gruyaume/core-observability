# How-to configure Prometheus and Grafana to monitor Ella Core

In this guide, we will set up Prometheus and Grafana to monitor Ella Core and import a pre-built dashboard. This guide assumes Ella Core is already running on a system (available at `http://192.168.40.40:5002`). For more information on Observability in Ella Core, please refer to the [Observability documentation](https://docs.ellanetworks.com/reference/observability/).

## 1. Install Prometheus and Grafana

On the host where the observabiltity stack will run, follow these steps:

Clone this repository:

```bash
git clone https://github.com/gruyaume/core-observability.git
```

Go to the `core-observability` directory:

```bash
cd core-observability
```

Edit `prometheus.yml` with the correct Ella Core target (replace `192.168.40.40:5002` with the actual IP of your Ella Core instance).

> Note: If Ella Core is running with TLS enabled, you will need to change the `scheme` to `https` and add the appropriate TLS configuration in `prometheus.yml`. Refer to the [Prometheus documentation](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#tls_config) for more details.

Install Prometheus and Grafana using Docker Compose:

```bash
docker-compose up -d
```

Validate that both Prometheus and Grafana are running using `docker ps`:

```bash
guillaume@courge:~/code/core-observability$ docker ps
CONTAINER ID   IMAGE                    COMMAND                  CREATED         STATUS         PORTS                                         NAMES
e6ec5af30a1e   grafana/grafana:latest   "/run.sh"                9 minutes ago   Up 9 minutes   0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp   grafana
6a10f1248bc8   prom/prometheus:latest   "/bin/prometheus --c…"   9 minutes ago   Up 9 minutes   0.0.0.0:9090->9090/tcp, [::]:9090->9090/tcp   prometheus
```

## 2. Create a Grafana dashboard

Access Grafana at `http://localhost:3000` (default credentials: `admin`/`admin`).

Click on "Dashboards" -> "New" -> "Import" and enter the following dashboard ID: `24751`. After clicking on "Load", select the Prometheus data source and click "Import".

You can now monitor Ella Core metrics using the imported dashboard.

## 3. Conclusion

From here, you can explore the various metrics collected by Prometheus (using the "Explore" or "Drilldown" features in Grafana) and customize the dashboard to fit your needs. You can also set up alerts in Prometheus based on specific thresholds for your metrics.
