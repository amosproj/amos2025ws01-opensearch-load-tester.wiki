# **Environment Variables**

This page documents all environment variables used in the OpenSearch Load Tester project.
Variables are grouped by service:

* TestDataGenerator
* LoadGenerator
* MetricsReporter
* OpenSearch Test Target

Each variable includes its default value, description, and when it should be changed.

---

# **TestDataGenerator – Environment Variables**

These variables configure how test data is generated and preloaded into OpenSearch.

### **Table: TestDataGenerator Variables**

| Variable                                                 | Default                                                                  | Description                                             | Usage                                                             |
| -------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------- | ----------------------------------------------------------------- |
| SPRING_APPLICATION_NAME                                  | testdata-generator                                                       | Name of the Spring Boot application.                    | Mainly for logs; normally not changed.                            |
| OPENSEARCH_URL                                           | [http://test-target-opensearch:9200/](http://test-target-opensearch:9200) | URL of the OpenSearch instance to write test data into. | Change if OpenSearch runs under a different host or port.         |
| DATA_GENERATION_MODE                                     | dynamic                                                                  | Defines how documents are created.                      | `dynamic` generates data at runtime; extendable for future modes. |
| DATA_GENERATION_DOCUMENT_TYPE                            | ano                                                                      | Type of document to generate.                           | Use `ano` or `duo` depending on which index type you want.        |
| DATA_GENERATION_COUNT                                    | 10                                                                       | Total number of documents to create.                    | Increase to preload larger datasets.                              |
| LOGGING_LEVEL_ROOT                                       | ERROR                                                                    | Global logging level.                                   | Change to `INFO` or `DEBUG` when troubleshooting.                 |
| LOGGING_LEVEL_OR_ELASTICSEARCH                           | ERROR                                                                    | Logging level for OpenSearch client.                    | Normally unchanged.                                               |
| LOGGING_LEVEL_COM_OPENSEARCHLOADTESTER_TESTDATAGENERATOR | INFO                                                                     | Logging for TestDataGenerator package.                  | Increase to `DEBUG` for deep debugging.                           |

---

# **LoadGenerator – Environment Variables**

These variables define how queries are executed and how performance metrics are sent to the MetricsReporter.

### **Table: LoadGenerator Variables**

| Variable                                             | Default                                                                  | Description                                               | Usage                                                |
| ---------------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------- | ---------------------------------------------------- |
| SPRING_APPLICATION_NAME                              | load-generator                                                           | Name of the Spring Boot application.                      | Normally not changed.                                |
| OPENSEARCH_URL                                       | [http://test-target-opensearch:9200/](http://test-target-opensearch:9200) | URL of the OpenSearch instance the LoadGenerator queries. | Change if OpenSearch runs elsewhere.                 |
| METRICS_REPORTER_URL                                 | [http://metrics-reporter:8080/api/](http://metrics-reporter:8080/api/)   | Base URL for metrics submission.                          | Modify if MetricsReporter runs on another host/port. |
| LOGGING_LEVEL_ROOT                                   | ERROR                                                                    | Global logging level.                                     | Change to `INFO` or `DEBUG` when analyzing runs.     |
| LOGGING_LEVEL_ORG_ELASTICSEARCH                      | ERROR                                                                    | Logging for OpenSearch client.                            | Rarely changed.                                      |
| LOGGING_LEVEL_COM_OPENSEARCHLOADTESTER_LOADGENERATOR | INFO                                                                     | Logging for LoadGenerator package.                        | Increase to `DEBUG` during troubleshooting.          |

---

# **MetricsReporter – Environment Variables**

These variables control how metrics are aggregated and exposed.

### **Table: MetricsReporter Variables**

| Variable                                               | Default          | Description                                | Usage                                    |
| ------------------------------------------------------ | ---------------- | ------------------------------------------ | ---------------------------------------- |
| SPRING_APPLICATION_NAME                                | metrics-reporter | Application name.                          | Affects logs and dashboards.             |
| LOAD_GENERATOR_REPLICAS                                | 1                | Expected number of LoadGenerator replicas. | Update when scaling.                     |
| LOGGING_LEVEL_ROOT                                     | ERROR            | Global logging level.                      | Set to `INFO` or `DEBUG` when debugging. |
| LOGGING_LEVEL_ORG_ELASTICSEARCH                        | ERROR            | Logging for OpenSearch client.             | Usually unchanged.                       |
| LOGGING_LEVEL_COM_OPENSEARCHLOADTESTER_METRICSREPORTER | INFO             | Logging level for MetricsReporter package. | Increase to `DEBUG`.                     |

---

# **OpenSearch Test Target – Environment Variables**

These variables configure the embedded OpenSearch test cluster.

### **Table: OpenSearch Target Variables**

| Variable                | Default           | Description                                 | Usage                                       |
| ----------------------- | ----------------- | ------------------------------------------- | ------------------------------------------- |
| DISABLE_SECURITY_PLUGIN | true              | Disables authentication and TLS.            | Keep true for local development/testing.    |
| discovery.type          | single-node       | Starts OpenSearch as a single-node cluster. | Change only for multi-node setups.          |
| OPENSEARCH_JAVA_OPTS    | -Xms512m -Xmx512m | JVM heap size.                              | Increase for heavy loads or large datasets. |

---

# **Common Logging Variables**

The following variables may be used across multiple services:

| Variable                     | Description                             |
| ---------------------------- | --------------------------------------- |
| LOGGING_LVL_ROOT             | Overrides global logging level.         |
| LOGGING_LVL_ELASTIC          | Controls all OpenSearch client logging. |
| LOGGING_LVL_TESTDATA_GEN     | Logging level for TestDataGenerator.    |
| LOGGING_LVL_LOAD_GEN         | Logging level for LoadGenerator.        |
| LOGGING_LVL_METRICS_REPORTER | Logging level for MetricsReporter.      |

These allow centralized configuration via a `.env` file.

---

# **How to Override Environment Variables**

### **Using a `.env` file**

```
OPENSEARCH_URL=http://localhost:9200
DATA_GENERATION_COUNT=5000
LOGGING_LVL_ROOT=INFO
```

### **Overriding inline**

```
docker compose run -e DATA_GENERATION_COUNT=20000 testdata-generator
```

### **Overriding inside docker-compose.yml**

```yaml
environment:
  - DATA_GENERATION_COUNT=20000
```

# YAML Scenario Configuration

The **LoadGenerator** supports scenario-based configuration using YAML files.
Each scenario YAML file defines how a load test behaves: duration, QPS, concurrency, and the type of queries executed against OpenSearch.

Scenarios are stored in:

```
./load-generator/scenarios/
```

The scenario used at runtime is selected via:

```
SCENARIO_CONFIG_PATH
```

Default:

```
scenarios/default-scenario.yaml
```

---

# 1. Purpose of Scenario YAML Files

A Scenario YAML file allows users to:

* Define **how long** a test should run
* Control **queries per second (QPS)**
* Configure **warm-up** and **ramp-up** phases
* Adjust **concurrency parameters** (clients, threads)
* Specify **which query type** the LoadGenerator should execute
* Pass **query parameters** (e.g., year ranges)

---

# 2. Scenario File Structure

Below is the default scenario configuration included in the project:

```yaml
name: default-scenario
document_type: ANO
duration: PT5M
queries_per_second: 50
warm_up_duration: PT30S
ramp_up_duration: PT1M
concurrency:
  client_size: 10
  thread_pool_size: 5
query:
  type: YEAR_RANGE
  parameters:
    from: 2010
    to: 2025
```

---

# 3. Field-by-Field Explanation

This table explains each component of the scenario YAML.

### Scenario Metadata

| Field         | Example          | Description                                            |
| ------------- | ---------------- | ------------------------------------------------------ |
| name          | default-scenario | Human-readable name for identifying scenarios.         |
| document_type | ANO              | Document/index type the scenario targets (ANO or DUO). |

The `parameters` section depends on the selected query type.

---

# 4. Changing the Scenario File

You can create multiple scenario files, for example:

### `scenarios/heavy-load.yaml`

```yaml
name: heavy-load
document_type: ANO
duration: PT5M
queries_per_second: 200
warm_up_duration: PT1M
ramp_up_duration: PT2M
concurrency:
  client_size: 50
  thread_pool_size: 20
query:
  type: YEAR_RANGE
  parameters:
    from: 2024
    to: 2025
```

Then select it using:

### Option A — `.env` file

```
SCENARIO_CONFIG_PATH=scenarios/heavy-load.yaml
```

### Option B — Inline override

```
SCENARIO_CONFIG_PATH=scenarios/heavy-load.yaml docker compose up load-generator
```

### Option C — Modify docker-compose

```yaml
environment:
  - SCENARIO_CONFIG_PATH=scenarios/heavy-load.yaml
```

---

# 5. How the LoadGenerator Uses Scenario YAML

1. The YAML directory is mounted into the container:

   ```yaml
   - ./load-generator/scenarios:/app/scenarios:ro
   ```

2. LoadGenerator reads the file from:

   ```
   /load-generator/scenarios/<file>
   ```

3. The scenario fields control:

   * internal thread pool
   * QPS controller
   * warm-up behavior
   * ramp-up behavior
   * selected query type
   * query parameters
   * test duration

4. Metrics are sent to MetricsReporter automatically.

---

# 6. Creating Your Own Scenario (Step-by-Step)

1. Create a new `.yaml` file in:

   ```
   load-generator/scenarios/
   ```

2. Add your scenario fields.

3. Adjust:

   * duration
   * QPS
   * query type
   * concurrency

4. Select it using:

   ```
   SCENARIO_CONFIG_PATH=scenarios/my-scenario.yaml
   ```

5. Start the system:

   ```
   docker compose up --build
   ```

---
