# General Overview

The OpenSearch Load Tester consists of three core modules, each running as its own Spring Boot application:

- **Test Data Generator** - Responsible for creating and indexing synthetic test data in the target OpenSearch instance.
- **Load Generator** - Executes the actual load test by sending parallel queries to the target OpenSearch instance.\
  It also collects performance metrics during execution and forwards them to the Metrics Reporter.
- **Metrics Reporter** - Collects and exposes all test metrics, making them easily accessible for analysis.

All three components, along with the OpenSearch test target, are orchestrated and managed using a single docker-compose setup.

<img src="https://github.com/user-attachments/assets/cd5133be-9ed2-4f6f-aabd-4883ce1b4761" alt="runtime_components_with_storage" width="800">
<br>
<em>Figure: OpenSearch Load Tester runtime architecture</em>

## Test Data Generator

The Test Data Generator consists of the following core code components:

### TestDataInitializer

Implements a `CommandLineRunner` that executes the following steps at application startup:

1. Create the target index in OpenSearch.
2. Generate a provided number of test documents.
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

## Load Generator

The Load Generator is responsible for executing load tests against the target OpenSearch instance and reporting performance metrics to the Metrics Reporter.
It consists of the following core code components:

### TestScenarioInitializer
Initializes and starts the load test on application startup: 
- optionally runs a warm-up phase 
- synchronizes global start across replicas 
- invokes the LoadRunner to execute the ScenarioConfig
- reports success or failure to the MetricsReporterClient.

### LoadTestStartSyncClient
- Registers the load generator as READY with the Metrics Reporter 
- polls the shared synchronization status until global start is allowed
- waits until the planned start time.

### ScenarioConfigLoader
Reads test scenario configuration from a YAML file and maps it into a `ScenarioConfig` object.

### Queries
- Generate parameterize query instances matching test data values 
- populate a query templates

**AbstractQuery**  
Base class that manages query parameters and the query template path 
- provides shared helpers  
- returns the template path together with resolved parameters for execution.

| File | Short description |
|---|---|
| `AnoClientByYearQuery.java` | Generates a query that filters Ano clients by a specific year, populates template parameters and returns the template path and parameters. |
| `AnoClientsAggregationQuery.java` | Builds an aggregation query over Ano clients (counts/metrics), fills parameters and returns the template path. |
| `AnoDisMaxExpensiveQuery.java` | Creates a `dis_max` query tuned to surface expensive Ano documents, supplies parameters and template path. |
| `AnoDisMaxQuery.java` | Produces a general `dis_max` query for Ano documents, populates parameters and returns the template. |
| `AnoMultiRegexQuery.java` | Generates a query with multiple regex conditions for Ano fields, fills regex parameters and returns the template path. |
| `AnoPayrollRangeQuery.java` | Builds a payroll range query (`from_year` / `to_year`) for Ano, sets range parameters and returns the template. |
| `AnoPayrollTypeLanguageQuery.java` | Generates a query filtering by payroll type and language for Ano, populates parameters and returns template path. |
| `AnoPrefixMatchQuery.java` | Creates a prefix match query on Ano fields, fills required parameters and returns the template. |
| `AnoPrefixRangeQuery.java` | Combines prefix and range criteria for Ano, populates parameters and returns the template path. |
| `DocNameRegexQuery.java` | Produces a regex-based query against document names, supplies the regex parameter and template path. |
| `DuoBookingByAmountRangeQuery.java` | Generates a booking query filtering by amount range for Duo, sets `from`/`to` amount parameters and returns the template. |
| `DuoBookingByClientAndStateQuery.java` | Builds a booking query that filters by client and state, fills parameters and returns the template path. |
| `DuoBookingByCostcenterAndDateQuery.java` | Creates a booking query filtering by cost center and date, populates date and costcenter parameters and returns the template. |
| `DuoClientByCustomerNumberQuery.java` | Generates a query retrieving Duo clients by customer number, fills parameter and returns template path. |
| `DuoClientByNameAndStateQuery.java` | Builds a query filtering Duo clients by name and state, populates parameters and returns the template. |
| `DuoComplexQuery.java` | Produces a composite/complex query combining multiple criteria for Duo data and returns template plus parameters. |
| `DuoDateRangeQuery.java` | Generates a date-range query for Duo documents (from/to), sets date parameters and returns the template. |
| `DuoInvoiceCategoryQuery.java` | Builds an invoice query filtering by category for Duo, fills category parameter and returns template path. |
| `DuoInvoiceDisMaxExpensiveQuery.java` | Creates a `dis_max` query targeting expensive Duo invoices, populates parameters and returns the template. |
| `DuoInvoiceDisMaxQuery.java` | Produces a general `dis_max` query for Duo invoices, sets parameters and returns the template. |
| `DuoMultiPrefixSortQuery.java` | Generates a query with multiple prefix filters and sorting for Duo, fills parameters and returns template. |
| `DuoMultiRegexQuery.java` | Builds a query using multiple regex filters for Duo fields, populates regex parameters and returns the template. |
| `DuoStateLocationQuery.java` | Creates a query that filters Duo documents by state and location, sets parameters and returns the template path. |
| `span/AnoSpanNearQuery.java` | Produces a `span_near` positional query for Ano fields, fills positional parameters and returns the template. |
| `span/DuoSpanNearQuery.java` | Generates a `span_near` positional query for Duo fields, supplies positional parameters and returns the template. |
| `specialized/AnoMoreLikeThisQuery.java` | Builds a `more_like_this` query for Ano to find similar documents, populates parameters and returns the template. |
| `specialized/DuoMoreLikeThisQuery.java` | Creates a `more_like_this` query for Duo to find similar documents, fills parameters and returns the template. |


### QueryPoolBuilder
Constructs a weighted pool of QueryType values from a ScenarioConfig's queryMix, where 
- textual entries add a single instance 
- object entries with type and percent add the type repeated percent times for weighted selection.

### QueryExecutionTask
Executes a single OpenSearch query from a JSON template 
- measures client-side round-trip time
- maps and handles errors to determine a status code 
- parses response hit counts and durations

and reports the resulting metrics to the MetricsCollector.

### LoadRunner
- Schedules and executes queries from a ScenarioConfig across worker threads
- flushes metrics
- performs graceful shutdown and cleanup.

### MetricsCollector
- Collects `MetricsDto` objects into a buffer and, when the configurable batch size is reached or on flush, 
- sends batches to the `MetricsReporterClient`.

### MetricsReporterClient
Serializes metrics and finish signals to JSON and POSTs them to the configured Metrics Reporter endpoints.

## Metrics Reporter

Design overview of the Metrics Reporter service that collects load-test metrics, aggregates them, and exports JSON/CSV reports.

### Purpose and scope

- Accept metrics from one or more load-generator replicas.
- Aggregate per-query results into a unified test-run report.
- Persist reports to disk (JSON + CSV) with minimal processing overhead.

### Data flow

1. Load generators POST metrics to `/api/addMetrics`.
2. Metrics are stored in a thread-safe map keyed by `loadGeneratorInstance`; the service counts received replicas.
3. When `load.generator.replicas` is reached, JSON/CSV export is triggered and a summary path is returned.
4. `ReportService` parses raw JSON responses, derives stats (avg/min/max for roundtrip and OpenSearch `took`), counts errors, and writes reports to `report.output.directory`.

### The Metrics Reporter consists of the following core code components:

- `MetricsReporterApplication` (`metrics-reporter/.../MetricsReporterApplication.java`): Spring Boot entrypoint.
- `ReportController` (`.../controller/ReportController.java`): REST API (`/api/addMetrics`, `/api/health`); holds thread-safe storage and triggers report generation once all replicas report.
- `Metrics` (`.../dto/Metrics.java`): In-memory DTO for one load generator’s batched metrics (aligned arrays of requestType/roundtrip/jsonResponse).
- `QueryResult` (`.../dto/QueryResult.java`): Per-query record with derived fields (roundtrip, opensearch took, hits, error flag).
- `TestRunReport` (`.../dto/TestRunReport.java`): Aggregate report containing statistics, totals, instances, and all `QueryResult` entries.
- `ReportService` (`.../service/ReportService.java`): Converts `Metrics` → `QueryResult`, calculates statistics, appends to JSON/CSV, manages report paths and initialization.

### API contract

- `POST /api/addMetrics`: expects aligned arrays; validates presence of `requestType`, `roundtripMilSec`, `jsonResponse`, `loadGeneratorInstance`. On completion of expected replicas, returns paths to generated reports. Uses synchronized handler and `ConcurrentHashMap` + `AtomicInteger` for safety.
- `GET /api/health`: simple liveness check.

### Report formats

- JSON (`report.json.filename`): pretty-printed, contains statistics (avg/min/max), totals, load-generator instances, and full query results.
- CSV (`report.csv.filename`): per-query rows (instance, request type, roundtrip, OpenSearch took, hits count, hasError, raw response).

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

- To add new derived metrics, extend `QueryResult` and `TestRunReport.Statistics`, then update `ReportService.calculateStatistics`.
