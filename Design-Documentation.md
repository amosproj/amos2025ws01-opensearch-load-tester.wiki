# General Overview

The OpenSearch Load Tester consists of three core modules, each running as its own Spring Boot application:
- **Test Data Generator** - Responsible for creating and indexing synthetic test data in the target OpenSearch instance.
- **Load Generator** - Executes the actual load test by sending parallel queries to the target OpenSearch instance.\
It also collects performance metrics during execution and forwards them to the Metrics Reporter.
- **Metrics Reporter** - Collects and exposes all test metrics, making them easily accessible for analysis.

All three components, along with the OpenSearch test target, are orchestrated and managed using a single docker-compose setup.

## Test Data Generator

The Test Data Generator implements a `CommandLineRunner` that executes the following steps at application startup:
1. Create the target index in OpenSearch.
2. Generate a provided number of test documents.
3. Bulk-index all generated documents into the target OpenSearch in a single request.
4. Refresh the index to ensure that the documents are immediately visible.

After the test data initialization completes successfully, the Test Data Generator terminates automatically.

### Configuration Options

The behavior of the Test Data Generator can be customized through environment variables in the `docker-compose.yaml`.\
Users can configure the following parameters:

#### DATA_GENERATION_MODE
To do ...
- `dynamic`: To do ...
- `persistent `: To do ...

#### DATA_GENERATION_DOCUMENT_TYPE
To do ...
- `ano`: To do ...
- `duo`: To do ...

#### DATA_GENERATION_COUNT
To do ...

## Load Generator
To do ...

## Metrics Reporter
To do ...