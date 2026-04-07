#Marko Korovin Portfolio

## Projects:
### Cloud Native Backend - Polar Bookshop

This is a cloud-native microservices backend for the fictional Polar Bookshop application, inspired by the book Cloud Native Spring in Action. The system is built using Spring Boot, PostgreSQL, Redis, RabbitMQ, and Git-based centralized configuration, following best practices in microservice architecture.

- [Catalog-service](https://github.com/markondopolo/catalog-service)

Manages the book catalog (CRUD operations), exposing APIs for book metadata.

Technology: Spring Boot, PostgreSQL, JDBC

- [Config-service](https://github.com/markondopolo/config-service)

Provides centralized configuration for all services by reading from a Git-based config repo.

Technology: Spring Boot (Spring Cloud Config Server)
 
- [Order-service](https://github.com/markondopolo/order-service)

Handles purchasing logic, stores order data, and emits events for downstream services.

Technology: Spring Boot, PostgreSQL, R2DBC, RabbitMQ
- [Edge-service](https://github.com/markondopolo/edge-service)

Serves as the API gateway, handling routing, cross-cutting concerns (security, rate limiting, etc.).

Technology: Spring Boot (Spring Cloud Gateway)
- [Dispatcher-service](https://github.com/markondopolo/dispatcher-service)

Listens for order events and simulates order dispatching.

Spring Boot, RabbitMQ
- [Polar-deployment](https://github.com/markondopolo/polar-deployment)

Deployment configuration and orchestration for the full system, suitable for cloud platforms.

Technology: Kubernetes manifests, Docker, Docker-compose, Tilt, Shell scripts
- [Config-repo](https://github.com/markondopolo/config-repo)

Stores externalized configuration for services, consumed by the config server.

Technology: Git

### Architecture of Polar Bookshop: 
The cloud native system comprises application and data
services with different responsibilities. For clarity, the security and observability services are not shown.

<img width="725" height="1035" alt="Screenshot 2025-08-04 at 16 32 55" src="https://github.com/user-attachments/assets/f279ee41-b415-484a-94fd-e7c50a2c868b" />
