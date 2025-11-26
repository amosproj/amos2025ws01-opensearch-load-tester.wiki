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

#### TestDataInitializer

Implements a `CommandLineRunner` that executes the following steps at application startup:
1. Create the target index in OpenSearch.
2. Generate a provided number of test documents.
3. Bulk-index all generated documents into the target OpenSearch in a single request.
4. Refresh the index to ensure that the documents are immediately visible.

#### DataGenerator

Creates test documents with randomized values for the target OpenSearch instance.

- `DynamicDataGenerator`: Generates randomized documents without persisting them locally.
- `PersistentDataGenerator`: Generates and stores randomized documents locally (default output: /data/testdata.json).\
On subsequent executions, the generator reuses the existing file unless it is manually removed.

#### FileStorageService
Saves and loads test documents provided by the `PersistentDataGenerator`.

#### OpenSearchDataService
Provides operations for creating OpenSearch indices and performing bulk indexing of documents.

## Load Generator

The Load Generator consists of the following core code components:

#### ScenarioConfigLoader
Reads test scenario configuration from a YAML file and maps it into a `ScenarioConfig` object.

#### ScenarioInitializer
Implements a `CommandLineRunner` that executes the provided test scenario at application startup.

#### LoadRunnerService
Handles the creation, execution and collection of execution threads. It is responsible for the LoadGenerator's workflow.
Implements an `execute()` method which execute a LoadTest by given parameters.

#### QueryExecution Interface
Implements a `run()` method for one single execution of a query. 
`OpenSearchQueryExecution` is a specialized class for OpenSearch queries.

#### MetricsCollector
Receives and stores metrics from each QueryExecution.

#### Metrics Reporter Client
When triggered, it sends all metrics data to the MetricsReporter component by HTTP request.

## Metrics Reporter

The MetricsReporter consists of the following core code components:

#### ReportController
Receives all metrics data from all LoadGenerators by API endpoint and stores them.

#### ReportCreator
Creates and stores the final report. Performs all neccesary post-processing of data.