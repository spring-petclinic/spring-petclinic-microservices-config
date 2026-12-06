# spring-petclinic-microservices-config

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Externalized Spring Cloud Config repository for the [Spring PetClinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) distributed application.

## Overview

This repository is served by `spring-petclinic-config-server` in [spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) when running locally, with Docker Compose, or with the Helm chart in `spring-cloud` mode.

It contains:

- `application.yml`: common configuration shared across all microservices (Actuator exposure, tracing, Eureka, HSQLDB defaults, and the `docker`, `mysql`, and `chaos-monkey` Spring profiles).
- `<service-name>.yml`: service-specific configuration (`admin-server`, `api-gateway`, `customers-service`, `discovery-server`, `genai-service`, `vets-service`, and `visits-service`).

## Local testing

To test configuration changes locally without pushing to GitHub, start `config-server` with the `native` profile and point `GIT_REPO` to your local clone, or override `SPRING_CLOUD_CONFIG_SERVER_GIT_URI` (and optionally `SPRING_CLOUD_CONFIG_SERVER_GIT_DEFAULT_LABEL`) to point to a local repository.

See the [spring-petclinic-microservices README](https://github.com/spring-petclinic/spring-petclinic-microservices#readme) for build, Docker Compose, and Kubernetes / Helm instructions.
