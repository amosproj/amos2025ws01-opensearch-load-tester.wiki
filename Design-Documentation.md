# General Overview

The **OpenSearch Load Tester** consists of three core modules, each running as its own Spring Boot application:
- **Test Data Generator** - Creates and indexes test data in the target OpenSearch instance.
- **Load Generator** - Generates the actual load against the target OpenSearch instance by sending parallel queries.
- **Metrics Reporter** - Collects and exposes the test results.

All three components, along with the OpenSearch test target, are orchestrated and managed using a single docker-compose setup.

## Test Data Generator

The Test Data Generator implements a `CommandLineRunner` that executes the following steps at application startup:
1. Create the target index in OpenSearch.
2. Generate a provided number of test documents.
3. Bulk-index all generated documents into the target OpenSearch in a single request.
4. Refresh the index to ensure that the documents are immediately visible.

After the test data initialization completes successfully, the Test Data Generator terminates automatically.