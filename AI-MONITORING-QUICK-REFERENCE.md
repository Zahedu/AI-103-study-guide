# Monitor AI systems and data: quick reference

Monitor the request path from the application through agent orchestration, model calls, tools, retrieval, and source data.

## Signals to track

- **Reliability:** Requests and agent runs, success rates, error counts, and failed tool calls.
- **Performance:** End-to-end latency and time spent in model calls, tools, and retrieval.
- **Usage:** Request volume and input/output token consumption.
- **Agent traces:** Correlated steps, model inputs/outputs, tool calls, arguments, results, timestamps, latency, and errors. Traces help isolate the failing stage.
- **Ingestion and index health:** Indexer run status, processed documents, warnings, failures, and freshness. A successful run can still contain individual document errors, so inspect run details.
- **Retrieval quality:** Whether representative queries return the right passages, with useful relevance and coverage. Low service latency does not guarantee useful evidence.
- **Answer quality and safety:** Evaluate representative outputs for relevance, grounding, and safety; compare with baselines to spot changes over time.

## Troubleshooting sequence

When answer accuracy drops, inspect agent traces and tool results first. Check whether ingestion or indexing changed or failed. Then run representative queries and compare retrieved evidence with expected relevant passages. If evidence is unchanged, inspect the generation step and its context; if evidence is missing or irrelevant, investigate retrieval settings or the index/source data.

## Privacy and access

Trace records can contain user prompts, model output, and tool arguments/results. Restrict telemetry access and configure retention to match the application's data handling requirements.

## Exam cue

Correlate signals over the same time range; use traces to locate a failing stage, and evaluate retrieval relevance separately from service health metrics.

## Current documentation

- [Foundry tracing and data handling](https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-data)
- [Project-level monitoring in Foundry](https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/monitor-project)
- [Monitor Azure AI Search indexers](https://learn.microsoft.com/en-us/azure/search/search-monitor-indexers)
