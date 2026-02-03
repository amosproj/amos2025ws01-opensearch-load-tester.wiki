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

#### Data Generation Initializer
*(Implementation: `TestdataInitializer`)*

The **Data Generation Initializer** is the startup entry point of the Test Data Generator application. It is responsible for triggering and orchestrating the complete test data preparation process when the service starts.

##### Startup responsibility

The initializer implements `CommandLineRunner` and is executed automatically during application startup. Its sole responsibility is **orchestration**; it does not generate documents itself and does not directly interact with the OpenSearch client.

##### Configuration-driven behavior

The initializer relies on `DataGenerationProperties` to determine:

- `documentType` (e.g. `ANO`, `DUO`)
- `mode` (`DYNAMIC | PERSISTENT`)

Based on these properties, it selects the appropriate index definition and initiates the data generation workflow.

##### Startup workflow

- **Index selection**:  
  Chooses the index model based on `documentType`:
    - `ANO` → `AnoIndex`
    - `DUO` → `DuoIndex`

- **Index creation**:  
  Calls `openSearchDao.createIndex(...)` with the index name, settings, and mappings.

- **Data generation & indexing**:  
  Delegates the complete generation and indexing process to  
  `DataGenerationService.generateAndIndexTestData(indexName)`.

- **Index refresh**:  
  Ensures all indexed documents are immediately searchable by calling  
  `openSearchDao.refreshIndex(indexName)`.

##### Division of responsibilities

- Index lifecycle operations are delegated to **OpenSearch DAO**.
- Data generation and batching logic are delegated to **Data Generation Service**.

The initializer acts as a thin, deterministic startup coordinator.

#### Data Generation Service
*(Implementation: `DataGenerationService`)*

The **Data Generation Service** is the central orchestration and control component of the Test Data Generator. It manages the end-to-end workflow of generating test documents and indexing them into OpenSearch, without creating document content itself or directly interacting with the OpenSearch client.

##### Configuration-driven behavior

The service interprets `DataGenerationProperties` to control its execution flow based on:

- `mode` (`DYNAMIC | PERSISTENT`)
- `count` (number of documents to generate)
- `batchSize` (size of indexing batches)
- `documentType` (e.g. `ANO`, `DUO`)

##### Workflow orchestration

- **Entry point**:  
  `generateAndIndexTestData(indexName)` logs start and completion and branches based on the configured mode.

- **Dynamic mode**:  
  Documents are generated in batches (`generateData(documentType, currentBatchSize)`) and immediately indexed via  
  `openSearchDao.bulkIndexDocuments(...)`.  
  Progress is logged as `generatedDocs / totalCount`.

- **Persistent mode**:  
  A complete dataset is loaded or generated once via the **Document Generator** and then indexed in batches using `subList(...)`.

##### Resilience against OpenSearch backpressure (HTTP 413 / 429)

If `OpenSearchDao` throws an `OpenSearchDataAccessException` caused by a `ResponseException`:

- For **413 (Payload Too Large)** or **429 (Too Many Requests)**, the batch size is dynamically reduced (`batchSize / 2`) and the operation is retried after a short delay (`RETRY_DELAY_MS`).
- If the batch size can no longer be reduced, the exception is escalated.

##### Division of responsibilities

- Document creation is delegated to the **Document Generator** (`DataGenerator`).
- All OpenSearch communication is delegated to the **OpenSearch DAO** (`OpenSearchDao`).

#### Document Generator
*(Implementation: `DataGenerator`, `DynamicDataGenerator`, `PersistentDataGenerator`)*

The **Document Generator** is responsible for creating synthetic test documents. It encapsulates all data generation logic and is fully independent of indexing, batching, or persistence concerns.

##### Public API (`DataGenerator`)

Unified interface:

```java
List<Document> generateData(DocumentType documentType, int count);
```
This interface allows the Data Generation Service to generate data without depending on a concrete implementation.

##### DynamicDataGenerator

- Generates random documents entirely in memory.
- Dispatches generation based on `DocumentType`:
    - `ANO` → `AnoDocument.random()`
    - `DUO` → `DuoDocument.random()`
- Throws `IllegalArgumentException` for unsupported document types.

##### PersistentDataGenerator

- Enables reuse of identical datasets across multiple executions.
- First attempts to load existing data from `FileStorageService`  
  (e.g. `load(AnoDocument.class)`).
- If no data is available, new documents are generated via `DynamicDataGenerator`,
  persisted using `storageService.save(...)`, and then returned.

The decision **“load existing data vs. generate new data”** is handled entirely within the generator (`PersistentDataGenerator`).  
The Data Generation Service only decides **how** the data is indexed (streaming batches vs. dataset batching).

#### File Storage
*(Implementation: `FileStorageService`)*

File Storage provides the persistence layer for document collections in persistent generation mode. It encapsulates file system access and JSON serialization so that other components remain storage-agnostic.

**Technology & format**
- JSON serialization using Jackson `ObjectMapper`
- `JavaTimeModule` enabled for Java Time types
- ISO-formatted date output (timestamps disabled)

**Save behavior**
- Creates required directories and the target file if they do not exist.
- Writes the complete `List<Document>` to disk as JSON.
- I/O errors are propagated as `FileStorageException`.

**Load behavior**
- If the file does not exist, returns an empty list.
- Otherwise, deserializes the file into `List<targetClass>` using a Jackson `CollectionType`.
- Returns a defensive copy (`new ArrayList<>(...)`) to avoid unintended side effects.

Saves and loads test documents provided by the `PersistentDataGenerator`.

#### OpenSearch DAO
*(Implementation: `OpenSearchDao`)*

The **OpenSearch DAO** encapsulates all interactions with OpenSearch and serves as the dedicated data access layer of the Test Data Generator.

##### Responsibility

The DAO provides a clean, high-level abstraction for OpenSearch operations, shielding higher layers from the OpenSearch Java client API and transport details.

##### Provided operations

- **Index existence check**
    - Uses the OpenSearch Indices API to verify whether an index already exists.

- **Index creation**
    - Creates an index only if it does not exist.
    - Supports optional index settings and mappings.
    - Uses OpenSearch defaults when settings or mappings are omitted.

- **Bulk document indexing**
    - Converts document collections into OpenSearch `BulkOperation`s.
    - Executes bulk indexing using the Bulk API.
    - Detects partial failures and aggregates error details.

- **Index refresh**
    - Forces a refresh to make newly indexed documents searchable immediately.

##### Error handling

All unexpected OpenSearch-related errors are wrapped in a custom
`OpenSearchDataAccessException`.

This ensures:
- Consistent error propagation
- Clear separation between infrastructure failures and business logic

##### Division of responsibilities

- The DAO **does not** generate documents.
- The DAO **does not** manage batching or retries.
- The DAO strictly performs OpenSearch operations requested by higher-level services.

#### OpenSearch Client
*(Implementation: `OpenSearchClientConfig`)*

The **OpenSearch Client** component creates and provides the OpenSearch Java client that allows the Test Data Generator to communicate with an OpenSearch cluster. It reads the OpenSearch endpoint from the application configuration, sets up the connection, and exposes the client as a Spring bean so it can be reused by other components, mainly the OpenSearch DAO.

## Load Generator

The Load Generator consists of the following core code components:

#### ScenarioConfigLoader

Reads test scenario configuration from a YAML file and maps it into a `ScenarioConfig` object.

#### ScenarioInitializer

Implements a `CommandLineRunner` that executes the provided test scenario at application startup.

#### LoadRunnerService

Handles the creation, execution and collection of execution threads. It is responsible for the Load Generator's workflow.
Implements an `execute()` method which executes a load test by given parameters.

#### QueryExecution Interface

Implements a `Runnable` `run()` method for one single execution of a query.
`OpenSearchQueryExecution` is a specialized class for OpenSearch queries.

#### MetricsCollector

Receives and stores metrics from each QueryExecution.

#### Metrics Reporter Client

When triggered, it sends all metrics data to the MetricsReporter component by HTTP request.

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
