# TLDR

To build and deploy the OpenSearch load-testing environment with a graphical user interface, run:

```
bash start-ui.sh rebuild
```

This command first builds the UI and opens an interface where you can configure and launch load tests with a few clicks.
When you click the "Start Load Test" button, the script builds all required Docker images and starts the complete OpenSearch load-tester stack.

To remove everything created during the build process (containers, volumes, and images), click the "clean" button.

---

# Requirements

The following tools must be installed:

- Java 25
- docker
- docker-compose
- make

---

# Docker Stack

The load-testing environment consists of the following containers specified in `docker-compose.yaml`:

| Container name         | Build context / image (assumption)       |
|------------------------|------------------------------------------|
| testdata-generator     | ./testdata-generator (built from source) |
| load-generator         | ./load-tester (built from source)        |
| metrics-reporter       | ./metrics-reporter (built from source)   |
| test-target-opensearch | Pulled from Docker Hub                   |
| alloy                  | Pulled from Docker Hub                   |
| loki                   | Pulled from Docker Hub                   |
| grafana                | Pulled from Docker Hub                   |

Alloy is used as a log shipper to send OpenSearch logs to Loki, which Grafana then visualizes.
Grafana can be accessed on port `3000` of the host machine. 
We provide pre-configured dashboards for monitoring OpenSearch performance during load tests.

The configuration files for Grafana and Loki and Alloy are located in the `deploy` directory.

## Dockerfiles

Each Spring Boot container has its own Dockerfile.

```
./testdata-generator/Dockerfile
./load-tester/Dockerfile
./metrics-reporter/Dockerfile
```

All applications use a version pinned multi stage Docker build.
The build stage uses `maven:3.9-eclipse-temurin-25` as base image and the runtime stage uses a minimal image based on `eclipse-temurin:25-jre-alpine`

The application is placed in the `/app` directory and executed using the non-root user `user` to reduce privilege escalation risks.

## Container orchestration

All images are managed through a single docker-compose.yaml file and are configured via a `.env` file.
The containers run inside the Docker bridge network `opensearch-loadtester-network` and communication takes place over HTTP using Docker DNS resolution.

# Deployment

You can choose between a graphical and an interactive deployment process via make on your CLI.

## Graphical

The source code of the UI is located in the `ui` directory.

### Make

For use on a system without a graphical interface, you may use the `Makefile`. The steps below describe how to initiate and control this process.

### Interactive setup via Make

First ensure that all required tools are installed. To deploy the full stack, start the interactive setup with:

```
make loadtest
```

The setup prompts for:
- how many load generators should be started
- how many test files should be uploaded to the OpenSearch instance
- what type of test data should be generated (ANO/DUO)

During this interaction, several tasks run automatically in the background:

```
make clean
make build
make run
```

These commands clean up the environment, build the Docker images, and start the complete system including OpenSearch, Alloy, Loki, and Grafana.

## Viewing logs

All container logs can be viewed with:

```
make logs
```

This attaches to the logs of every container defined in `docker-compose.yaml`.
To view logs of a specific container, use:

```
make logs <container-name>
```

## Resource usage

To display CPU and memory consumption of all running containers, use:

```
make status
```

---

## Available Make Commands

| Make command                     | Description                                          |
|----------------------------------|------------------------------------------------------|
| make build                       | Builds all Docker images                             |
| make run                         | Starts all containers                                |
| make stop                        | Stops all containers                                 |
| make logs                        | Shows all container logs                             |
| make logs testdata-generator     | Show logs for the `testdata-generator` container     |
| make logs load-generator         | Show logs for the `load-generator` container         |
| make logs metrics-reporter       | Show logs for the `metrics-reporter` container       |
| make logs test-target-opensearch | Show logs for the `test-target-opensearch` container |
| make logs loki                   | Show logs for the `loki` container                   |
| make logs alloy                  | Show logs for the `alloy` container                  |
| make logs grafana                | Show logs for the `grafana` container                |
| make loadtest                    | Interactive load test setup                          |
| make status                      | Shows CPU and memory usage of running containers     |
| make clean                       | Stops containers and removes volumes/images          |
| make help                        | Shows this help message                              |

---

## Convenience commands

For common tasks such as building images, stopping containers, or cleaning up the environment, use:

```
make build
make stop
make clean
```
