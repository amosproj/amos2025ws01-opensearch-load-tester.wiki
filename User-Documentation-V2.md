## Test Data Generator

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

### Scenario Config YAML

```yaml
---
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
