# Microservice Platform

This repository contains a small Spring Boot microservice platform with three modules:

- API_Gateway — edge gateway for routing requests to services
- Config_Server — centralized configuration server (serves configs under src/main/resources/config)
- Eureka_Server — service registry (Eureka)

## Prerequisites

- Java 17+ (or the version configured for the projects)
- Maven (optional - each module includes the wrapper scripts)

On Windows use the bundled wrapper `mvnw.cmd`. On macOS/Linux use `./mvnw`.

## Project Structure

- API_Gateway/
- Config_Server/
- Eureka_Server/

Each module is a standalone Spring Boot application with its own `pom.xml` and wrapper scripts.

## Build

From the repository root you can build each module individually or build all modules.

Build a single module (Windows):

```
cd API_Gateway
mvnw.cmd -DskipTests package
```

Build all modules (Windows):

```
cd API_Gateway
mvnw.cmd -DskipTests package
cd ../Config_Server
mvnw.cmd -DskipTests package
cd ../Eureka_Server
mvnw.cmd -DskipTests package
```

Or use the Maven wrapper from each module's directory on macOS/Linux with `./mvnw`.

## Run (recommended order)

1. Start the Config Server

```
cd Config_Server
mvnw.cmd spring-boot:run
```

2. Start the Eureka Server

```
cd ../Eureka_Server
mvnw.cmd spring-boot:run
```

3. Start the API Gateway

```
cd ../API_Gateway
mvnw.cmd spring-boot:run
```

Notes:

- Default ports and service names are configured in each module's `src/main/resources/application.yml`. If a port or URL conflicts with your environment, update that file before starting the service.
- The Config Server exposes configuration under `src/main/resources/config` (example files: `api-gateway.yml`, `event-service.yml`, `media-service.yml`, `user-service.yml`). The Gateway and other services fetch configuration from the Config Server at startup.
- Eureka dashboard is typically available at `http://localhost:8761` (confirm in `Eureka_Server` `application.yml`).

## Tests

Run tests for a module:

```
cd API_Gateway
mvnw.cmd test
```

## Troubleshooting

- If a service fails to start because it cannot contact the Config Server or Eureka, ensure the Config Server and Eureka Server are running and reachable.
- Check logs printed to the console for stack traces and port bindings.

## Contributing

Create issues or PRs for improvements. Keep changes small and focused per module.

## License

This repository does not include a license by default. Add a `LICENSE` file if you intend to open-source the project.
