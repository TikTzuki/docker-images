# Docker Images

A collection of Docker configurations for development services.

## Services

| Service                                     | Image                           | Version            | Port(s)         | Notes                              |
|---------------------------------------------|---------------------------------|--------------------|-----------------|------------------------------------|
| [ELK Stack](elk/)                           | elasticsearch, kibana, logstash | 9.3.0              | 9200, 5601      | Logging & search                   |
| [FastAPI](fastapi/)                         | debian                          | latest             | -               | Python + Oracle client             |
| [Prometheus](prometheus/)                   | prom/prometheus                 | v3.5.1             | 9090            | Metrics monitoring                 |
| [Grafana](grafana/)                         | grafana/grafana                 | 12.3.2             | 3000            | Monitoring dashboards              |
| [Keycloak](keycloak/)                       | quay.io/keycloak/keycloak       | 26.5.3             | 8888            | Identity provider                  |
| [MinIO](minio/)                             | quay.io/minio/minio             | RELEASE.2025-10-15 | 9000, 9001      | Object storage (last free release) |
| [MongoDB](mongo/)                           | mongo                           | 8.0                | 27017           | Document database                  |
| [MySQL](mysql/)                             | mysql                           | 8.4                | 3306            | Relational database                |
| [Nginx Proxy Manager](nginx-proxy-manager/) | jc21/nginx-proxy-manager        | 2.13.4             | 80, 443, 81     | Reverse proxy                      |
| [OpenVPN Monitor](openvpn-monitor/)         | ruimarinho/openvpn-monitor      | latest             | 8070            | VPN monitoring (no versioned tags) |
| [Oracle](oracle/)                           | gvenzl/oracle-free              | 23-slim            | 1521, 5500      | Oracle database                    |
| [PostgreSQL](postgres/)                     | postgres                        | 18                 | 5432            | Relational database                |
| [RabbitMQ](rabbitmq/)                       | rabbitmq                        | 4.2-management     | 5672, 15672     | Message broker                     |
| [Redis](redis/)                             | redis                           | 8.6                | 6379            | In-memory cache                    |
| [Temporal](temporal/)                       | temporalio/auto-setup           | 1.29.3             | 7233, 1090 (UI) | Workflow engine                    |
| [Zipkin](zipkin/)                           | openzipkin/zipkin               | 3.5.1              | 9411            | Distributed tracing                |

## Images Not Found

- **tiktzuki/oracle:21.3.0-ee** — Not found on Docker Hub. Replaced with `gvenzl/oracle-free:23-slim`.
- **MinIO** — MinIO stopped publishing free Docker images after Oct 2025. Using last available release
  `RELEASE.2025-10-15T17-29-55Z`.
- **ruimarinho/openvpn-monitor** — No versioned tags available, using `latest`.

## Usage

```bash
# Start a service
cd <service-name>
docker compose up -d

# Build from Dockerfile
cd <service-name>
docker build -t <service-name> .
```
