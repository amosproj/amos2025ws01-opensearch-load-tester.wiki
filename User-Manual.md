<h1>Environment Variables</h1>
<p>This page documents all environment variables used in the OpenSearch Load Tester project.<br>
Variables are grouped by service:</p>
<ul>
<li>
<p>TestDataGenerator</p>
</li>
<li>
<p>LoadGenerator</p>
</li>
<li>
<p>MetricsReporter</p>
</li>
<li>
<p>OpenSearch Test Target</p>
</li>
</ul>
<p>Each variable includes its default value, description, and when it should be changed.</p>
<hr>
<h2>TestDataGenerator – Environment Variables</h2>
<p>These variables configure how test data is generated and preloaded into OpenSearch.</p>
<h3>Table: TestDataGenerator Variables</h3>

Variable | Default | Description | Usage
-- | -- | -- | --
SPRING_APPLICATION_NAME | testdata-generator | Name of the Spring Boot application. | Mainly for logs; normally not changed.
OPENSEARCH_URL | http://test-target-opensearch:9200 | URL of the OpenSearch instance to write test data into. | Change if OpenSearch runs under a different host or port.
DATA_GENERATION_MODE | dynamic | Defines how documents are created. | dynamic generates data at runtime; extendable for future modes.
DATA_GENERATION_DOCUMENT_TYPE | ano | Type of document to generate. | Use ano or duo depending on which index type you want.
DATA_GENERATION_COUNT | 10 | Total number of documents to create. | Increase to preload larger datasets.
LOGGING_LEVEL_ROOT | ERROR | Global logging level. | Change to `INFO` or `DEBUG` when troubleshooting.
LOGGING_LEVEL_ORG_ELASTICSEARCH | ERROR | Logging level for OpenSearch client. | Normally left unchanged.
LOGGING_LEVEL_COM_
OPENSEARCHLOADTESTER_TESTDATAGENERATOR | INFO | Logging level for TestDataGenerator package. | Increase to `DEBUG` for deep debugging.


<h2>LoadGenerator – Environment Variables</h2>
<p>These variables define how queries are executed and how performance metrics are sent to the MetricsReporter.</p>
<h3>Table: LoadGenerator Variables</h3>

Variable | Default | Description | Usage
-- | -- | -- | --
SPRING_APPLICATION_NAME | load-generator | Name of the Spring Boot application (used in logs and monitoring). | Normally not changed; useful only if you want to identify multiple instances by name.
OPENSEARCH_URL | http://test-target-opensearch:9200 | URL of the OpenSearch instance the LoadGenerator sends queries to. | Change this if OpenSearch runs locally, externally, or on a different port/host.
METRICS_REPORTER_URL | http://metrics-reporter:8080/api/ | Base URL of the MetricsReporter REST API where metrics are submitted. | Modify this if the MetricsReporter runs in another container, another host, or exposes a different port.
LOGGING_LEVEL_ROOT | ERROR | Global logging level. | Change to `INFO` or `DEBUG` when analyzing load runs.
LOGGING_LEVEL_ORG_ELASTICSEARCH | ERROR | Logging for OpenSearch client code. | Rarely changed.
LOGGING_LEVEL_COM_
OPENSEARCHLOADTESTER_LOADGENERATOR | INFO | Logging level for LoadGenerator package. | Increase to `DEBUG` for troubleshooting.




<h2 data-start="3692" data-end="3734">MetricsReporter – Environment Variables</h2>

<p data-start="3736" data-end="3799">These variables control how metrics are aggregated and exposed.</p>

<h3 data-start="3801" data-end="3837">Table: MetricsReporter Variables</h3>

<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">


Variable | Default | Description | Usage
-- | -- | -- | --
SPRING_APPLICATION_NAME | metrics-reporter | Application name. | Affects logs and monitoring dashboards.
LOAD_GENERATOR_REPLICAS | 1 | Expected number of LoadGenerator replicas. | Update when LoadGenerator is scaled.
LOGGING_LEVEL_ROOT | ERROR | Global logging level. | Set to `INFO` or `DEBUG` when debugging.
LOGGING_LEVEL_ORG_ELASTICSEARCH | ERROR | Logging for OpenSearch client. | Usually unchanged.
LOGGING_LEVEL_COM_OPENSEARCHLOADTESTER_METRICSREPORTER | INFO | Logging level for MetricsReporter package. | Increase to `DEBUG` for troubleshooting metrics.


</div></div>

<h2 data-start="4583" data-end="4632">OpenSearch Test Target – Environment Variables</h2>

<p data-start="4634" data-end="4697">These variables configure the embedded OpenSearch test cluster.</p>

<h3 data-start="4699" data-end="4737">Table: OpenSearch Target Variables</h3>

<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

Variable | Default | Description | Usage
-- | -- | -- | --
DISABLE_SECURITY_PLUGIN | true | Disables authentication and TLS. | Should remain true for local development and testing.
discovery.type | single-node | Runs OpenSearch as a single-node cluster. | Change only when testing multi-node clusters.
OPENSEARCH_JAVA_OPTS | -Xms512m -Xmx512m | JVM heap size for OpenSearch. | Increase for higher load or large datasets.

</div></div>
<h2 data-start="5223" data-end="5250">Common Logging Variables</h2>

<p data-start="5252" data-end="5346">The following variables may be used across multiple services for consistent log configuration:</p>

<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

Variable | Description
-- | --
LOGGING_LVL_ROOT | Overrides global logging level.
LOGGING_LVL_ELASTIC | Controls all OpenSearch-client logging.
LOGGING_LVL_TESTDATA_GEN | Logging level for TestDataGenerator.
LOGGING_LVL_LOAD_GEN | Logging level for LoadGenerator.
LOGGING_LVL_METRICS_REPORTER | Logging level for MetricsReporter.

</div></div>

<p>These allow centralized control using a <code>.env</code> file.</p>
<hr>
<h2>How to Override Environment Variables</h2>
<h3>Using a <code>.env</code> file</h3>
<pre><code>OPENSEARCH_URL=http://localhost:9200
DATA_GENERATION_COUNT=5000
LOGGING_LVL_ROOT=INFO
</code></pre>
<h3>Overriding inline</h3>
<pre><code>docker compose run -e DATA_GENERATION_COUNT=20000 testdata-generator
</code></pre>
<h3>Overriding inside docker-compose.yml</h3>
<pre><code class="language-yaml">environment:
  - DATA_GENERATION_COUNT=20000
</code></pre>


</body></html>

* YAML Scenario Config (Sara)