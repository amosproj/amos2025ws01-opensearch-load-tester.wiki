# General Overview

The OpenSearch Load Tester consists of three core modules, each running as its own Spring Boot application:

- **Test Data Generator** - Responsible for creating and indexing synthetic test data in the target OpenSearch instance.
- **Load Generator** - Executes the actual load test by sending parallel queries to the target OpenSearch instance.\
  It also collects performance metrics during execution and forwards them to the Metrics Reporter.
- **Metrics Reporter** - Collects and exposes all test metrics, making them easily accessible for analysis.

All three components, along with the OpenSearch test target, are orchestrated and managed using a single docker-compose
setup.

<img src="https://github.com/user-attachments/assets/cd5133be-9ed2-4f6f-aabd-4883ce1b4761" alt="runtime_components_with_storage" width="800">
<br>
<em>Figure: OpenSearch Load Tester runtime architecture</em>

---

# Test Data Generator

The Test Data Generator module is a Spring Boot application responsible for populating a target OpenSearch with
synthetic test data. This module generates and indexes configurable test documents into OpenSearch, providing realistic
data sets for benchmarking and performance testing of the OpenSearch Load Tester application.

## Key Features

- **Multiple Document Types** - Supports different docuemnt schemas (`ANO` and `DUO`) with distinct index mappings
- **Flexible Data Generation Modes** - Configurable generation strategies (`dynamic` or `persistent` (Beta))
- **Automatic Initialization** - Executes automatically on application startup via `CommandLineRunner`
- **File Storage Support** - Ability to save and load generated documents locally
- **Big Data Support** - Ability to generate and index large volumes of test data efficiently

## Configuration

Behavior is controlled through `DataGenerationProperties` in `application.properties`, allowing customization of the
following parameters:

- `count`: Total number of test documents to generate and index
- `batch-size`: Number of documents to generate and index per batch (default: 1000)
- `document-type`: Type of documents to generate (`ANO` or `DUO`)
- `mode`: Data generation mode (`dynamic` or `persistent` (Beta))
- `output-path`: File path for saving and loading generated documents in `persistent` mode (default:
  `data/testdata.json`)

**Note on Persistent Mode:** Persistent mode is currently in beta. Persistence to the local file storage is not yet
performed in batches. As a result, using a very high `count` may lead to memory issues. It is recommended to keep the
count low or use Dynamic mode instead.

## Usage

Run as a standalone Spring Boot application or Docker container. The module automatically creates the configured index,
generates test data and refreshes the index for immediate visibility.

## Architecture

image

### TestDataInitializer

Implements a `CommandLineRunner` that executes the following steps at application startup:

1. Create the target index in OpenSearch.
2. Generate a provided number of test documents (batch-wise).
3. Bulk-index all generated documents into the target OpenSearch in a single request.
4. Refresh the index to ensure that the documents are immediately visible.

### DataGenerator

Creates test documents with randomized values for the target OpenSearch instance.

- `DynamicDataGenerator`: Generates randomized documents without persisting them locally.
- `PersistentDataGenerator`: Generates and stores randomized documents locally (default output: /data/testdata.json).\
  On subsequent executions, the generator reuses the existing file unless it is manually removed.

### FileStorageService

Saves and loads test documents provided by the `PersistentDataGenerator`.

### OpenSearchDataService

Provides operations for creating OpenSearch indices and performing bulk indexing of documents.

---

## Load Generator

The Load Generator is responsible for executing load tests against the target OpenSearch instance and reporting
performance metrics to the Metrics Reporter.
It consists of the following core code components:

### TestScenarioInitializer

Initializes and starts the load test on application startup:

- optionally runs a warm-up phase
- synchronizes global start across replicas
- invokes the LoadRunner to execute the ScenarioConfig
- reports success or failure to the MetricsReporterClient.

#### ScenarioConfigLoader.class

Reads test scenario configuration from a YAML file and maps it into a `ScenarioConfig` object.

### LoadTestStartSyncClient

- Registers the load generator as READY with the Metrics Reporter
- polls the shared synchronization status until global start is allowed
- waits until the planned start time.

### Query Strategy

- Generate parameterize query instances matching test data values
- fill out query template

##### AbstractQuery.class

Base class that manages query parameters and the query template path

- provides shared helpers
- returns the template path together with resolved parameters for execution.
  <br><br>

#### Available Queries

| File                                      | Short description                                                           |
|-------------------------------------------|-----------------------------------------------------------------------------|
| `AnoClientByYearQuery.java`               | Generates a query that filters Ano clients by a specific year               |
| `AnoClientsAggregationQuery.java`         | Builds an aggregation query over Ano clients (counts/metrics)               |
| `AnoDisMaxExpensiveQuery.java`            | Creates a `dis_max` query tuned to surface expensive Ano documents          |
| `AnoDisMaxQuery.java`                     | Produces a general `dis_max` query for Ano documents                        |
| `AnoMultiRegexQuery.java`                 | Generates a query with multiple regex conditions for Ano fields             |
| `AnoPayrollRangeQuery.java`               | Builds a payroll range query for Ano                                        |
| `AnoPayrollTypeLanguageQuery.java`        | Generates a query filtering by payroll type and language for Ano            |
| `AnoPrefixMatchQuery.java`                | Creates a prefix match query on Ano fields                                  |
| `AnoPrefixRangeQuery.java`                | Combines prefix and range criteria for Ano                                  |
| `DocNameRegexQuery.java`                  | Produces a regex-based query against document names                         |
| `DuoBookingByAmountRangeQuery.java`       | Generates a booking query filtering by amount range for Duo                 |
| `DuoBookingByClientAndStateQuery.java`    | Builds a booking query that filters by client and state                     |
| `DuoBookingByCostcenterAndDateQuery.java` | Creates a booking query filtering by cost center and date                   |
| `DuoClientByCustomerNumberQuery.java`     | Generates a query retrieving Duo clients by customer number                 |
| `DuoClientByNameAndStateQuery.java`       | Builds a query filtering Duo clients by name and state                      |
| `DuoComplexQuery.java`                    | Produces a composite/complex query combining multiple criteria for Duo data |
| `DuoDateRangeQuery.java`                  | Generates a date-range query for Duo documents (from/to)                    |
| `DuoInvoiceCategoryQuery.java`            | Builds an invoice query filtering by category for Duo                       |
| `DuoInvoiceDisMaxExpensiveQuery.java`     | Creates a `dis_max` query targeting expensive Duo invoices                  |
| `DuoInvoiceDisMaxQuery.java`              | Produces a general `dis_max` query for Duo invoices                         |
| `DuoMultiPrefixSortQuery.java`            | Generates a query with multiple prefix filters and sorting for Duo          |
| `DuoMultiRegexQuery.java`                 | Builds a query using multiple regex filters for Duo fields                  |
| `DuoStateLocationQuery.java`              | Creates a query that filters Duo documents by state and location            |
| `span/AnoSpanNearQuery.java`              | Produces a `span_near` positional query for Ano fields                      |
| `span/DuoSpanNearQuery.java`              | Generates a `span_near` positional query for Duo fields                     |
| `specialized/AnoMoreLikeThisQuery.java`   | Builds a `more_like_this` query for Ano to find similar documents           |
| `specialized/DuoMoreLikeThisQuery.java`   | Creates a `more_like_this` query for Duo to find similar documents          |

### QueryExecutionTask

Executes a single OpenSearch query from a JSON template

- measures client-side round-trip time
- maps and handles errors to determine a status code
- parses response hit counts and durations

and reports the resulting metrics to the MetricsCollector.

#### QueryPoolBuilder.class

Constructs a weighted pool of QueryType values from a ScenarioConfig's queryMix, where

- textual entries add a single instance
- object entries with type and percent add the type repeated percent times for weighted selection.

### LoadRunner

- Schedules and executes queries from a ScenarioConfig across worker threads
- ensures duration and error handling
- flushes metrics
- performs graceful shutdown and cleanup.

### MetricsCollector

- Collects `MetricsDto` objects into a buffer
- when the configurable batch size is reached or on flush sends batches to the `MetricsReporterClient`

### MetricsReporterClient

Serializes metrics data and finish signals to JSON.

- POSTs metrics data to `/api/addMetrics` Metrics Reporter endpoint
- POSTs finish signals to `/api/finish` Metrics Reporter endpoint

---

## Metrics Reporter

Design overview of the Metrics Reporter service that collects load-test metrics, aggregates them, and exports JSON/CSV
reports.

### Purpose and scope

- Accept metrics from one or more load-generator replicas.
- Aggregate per-query results into a unified test-run report.
- Persist reports to disk (JSON + CSV) with minimal processing overhead.

### Data flow

1. Load generators POST metrics to `/api/addMetrics`.
2. Metrics are stored in a thread-safe map keyed by `loadGeneratorInstance`; the service counts received replicas.
3. When `load.generator.replicas` is reached, JSON/CSV export is triggered and a summary path is returned.
4. `ReportService` parses raw JSON responses, derives stats (avg/min/max for roundtrip and OpenSearch `took`), counts
   errors, and writes reports to `report.output.directory`.

### The Metrics Reporter consists of the following core code components:

- `MetricsReporterApplication` (`metrics-reporter/.../MetricsReporterApplication.java`): Spring Boot entrypoint.
- `ReportController` (`.../controller/ReportController.java`): REST API (`/api/addMetrics`, `/api/health`); holds
  thread-safe storage and triggers report generation once all replicas report.
- `Metrics` (`.../dto/Metrics.java`): In-memory DTO for one load generator’s batched metrics (aligned arrays of
  requestType/roundtrip/jsonResponse).
- `QueryResult` (`.../dto/QueryResult.java`): Per-query record with derived fields (roundtrip, opensearch took, hits,
  error flag).
- `TestRunReport` (`.../dto/TestRunReport.java`): Aggregate report containing statistics, totals, instances, and all
  `QueryResult` entries.
- `ReportService` (`.../service/ReportService.java`): Converts `Metrics` → `QueryResult`, calculates statistics, appends
  to JSON/CSV, manages report paths and initialization.

### API contract

- `POST /api/addMetrics`: expects aligned arrays; validates presence of `requestType`, `roundtripMilSec`,
  `jsonResponse`, `loadGeneratorInstance`. On completion of expected replicas, returns paths to generated reports. Uses
  synchronized handler and `ConcurrentHashMap` + `AtomicInteger` for safety.
- `GET /api/health`: simple liveness check.

### Report formats

- JSON (`report.json.filename`): pretty-printed, contains statistics (avg/min/max), totals, load-generator instances,
  and full query results.
- CSV (`report.csv.filename`): per-query rows (instance, request type, roundtrip, OpenSearch took, hits count, hasError,
  raw response).

### Configuration (application.properties)

- `load.generator.replicas`: expected replica count before export (default 1).
- `report.output.directory`: default `./reports`.
- `report.json.filename`, `report.csv.filename`.
- `report.export.json.enabled`, `report.export.csv.enabled`.
- Logging: `logging.level.com.opensearchloadtester.metricsreporter`.

### Error handling and validation

- Rejects missing required fields with HTTP 400.
- Marks queries as errors if response contains `error` or JSON parsing fails.
- Unknown fields are ignored; metrics arrays must stay aligned to avoid partial data.

### Extensibility notes

- To add new derived metrics, extend `QueryResult` and `TestRunReport.Statistics`, then update
  `ReportService.calculateStatistics`.
