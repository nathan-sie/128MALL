# 128MALL — Distributed E-Commerce Platform

128MALL is a Java-based microservices e-commerce backend developed as a junior-year software engineering team project at Northeastern University in 2022. The project explores service decomposition, distributed communication, data access, and infrastructure for an online shopping platform.

## Architecture

The repository is organized as a multi-module Maven project. Separate storefront and administration gateways provide entry points to domain-specific services, while a shared module contains common code.

| Module | Responsibility |
| --- | --- |
| `newbee-mall-cloud-gateway-mall` | Storefront API gateway |
| `newbee-mall-cloud-gateway-admin` | Administration API gateway |
| `newbee-mall-cloud-goods-service` | Product catalog |
| `newbee-mall-cloud-order-service` | Order management |
| `newbee-mall-cloud-shop-cart-service` | Shopping cart |
| `newbee-mall-cloud-user-service` | User management |
| `newbee-mall-cloud-recommend-service` | Product recommendations |
| `newbee-mall-cloud-common` | Shared components |

## Technology Stack

| Framework / tool | Version or role |
| --- | --- |
| Java | 8 (original project target) |
| Maven | Multi-module build and dependency management |
| Spring Boot | 2.6.3 |
| Spring Cloud | 2021.0.1 |
| Spring Cloud Alibaba | 2021.0.1.0 |
| MyBatis Spring Boot Starter | 2.2.2 |
| Swagger | 3.0.0 |
| Lombok | 1.18.16 |

The original project architecture identifies the following infrastructure components:

| Concern | Technology |
| --- | --- |
| Service discovery and configuration | Nacos |
| Inter-service communication | OpenFeign |
| Client-side load balancing | Spring Cloud LoadBalancer |
| API routing | Spring Cloud Gateway |
| Circuit breaking | Sentinel |
| Distributed tracing | Spring Cloud Sleuth, Zipkin |
| Distributed transactions | Seata |
| Centralized logging | Elasticsearch, Logstash, Kibana |

## Team Project and My Contributions

I led a four-person student team, coordinated task allocation, and worked on integration across services. My project work included asynchronous inventory processing with Kafka and Redis distributed locks, Nacos-based service registration and discovery, and deployment on AWS EC2 with load balancing and auto-scaling.

These contributions describe the original team project; the public repository does not necessarily contain every deployment artifact or benchmark record.

## Getting Started

The original build targets Java 8. To inspect or attempt a local build, install a compatible JDK and Maven, then run:

```bash
git clone https://github.com/nathan-sie/128MALL.git
cd 128MALL
mvn clean package
```

Before attempting to start the services, review their configuration and provision the required external infrastructure, including service discovery, configuration, and database dependencies. Replace environment-specific settings with local values and keep credentials out of version control.

This is an archived academic project. A complete local deployment procedure and reproducible performance benchmark are not documented here; the build and startup steps have not been independently verified for a current environment.

## Acknowledgments and License

The repository retains NewBee Mall Cloud module names and upstream author attribution in its Maven configuration. Credit for the original framework and upstream code belongs to the [NewBee project and its contributors](https://github.com/newbee-ltd). This repository represents a student team project, not an independently authored implementation of the entire upstream codebase.

The repository is licensed under [GPL-3.0](LICENSE).
