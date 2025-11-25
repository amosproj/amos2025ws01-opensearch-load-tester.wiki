# Metrics Reporter

## What it does
- Collects metrics posted by load-generator replicas via REST.
- Aggregates per-query results into a single test-run report.
- Exports JSON/CSV with raw query responses for auditability.
- JSON with stats (avg/min/max)

## API
- `POST /api/addMetrics`  
  - Body (arrays must align by index):  
    ```json
    {
      "loadGeneratorInstance": "lg-instance-id",
      "requestType": ["q1", "q2"],
      "roundtripMilSec": [123, 87],
      "jsonResponse": ["{...raw OpenSearch...}", "{...}"]
    }
    ```  
  - On completion of all expected replicas, JSON/CSV reports are generated.
- `GET /api/health` → very simple health check.

## Configuration (application.properties)
- `load.generator.replicas` (default 1): number of expected load-generator instances (waits for completion).
- `report.output.directory` (default `./reports`)
- `report.json.filename` / `report.csv.filename`
- `report.export.json.enabled` / `report.export.csv.enabled`
- Logging: `logging.level.com.opensearchloadtester.metricsreporter` (INFO by default).

## Running locally
```bash
cd metrics-reporter
./mvnw spring-boot:run
# Health check
curl -s localhost:8080/api/health
# Send metrics sample
curl -X POST localhost:8080/api/addMetrics \
  -H "Content-Type: application/json" \
  -d @metrics.json
```

## Output
- Reports written to `reports/` by default.
- JSON includes stats, totals, load-generator instances, and full query results.
- CSV contains per-query rows (instance, request type, timings, hits, error flag, raw response).

## Notes
- Ensure array lengths in `requestType`, `roundtripMilSec`, and `jsonResponse` match.
- Error detection comes from the presence of `error` in the OpenSearch response payload.
