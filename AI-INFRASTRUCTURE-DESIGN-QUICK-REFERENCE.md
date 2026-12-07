# AI app and agent infrastructure: quick reference

Design the whole workload around its user experience, data, security boundary, traffic, and operational needs. A typical request travels from an app to an agent or orchestration layer, then to a model and any required tools or knowledge services.

## Plan the components and their connections

| Component | Design questions |
| --- | --- |
| **Application/client** | Where does the user request enter? How does the app authenticate, call the agent, handle timeouts, and present responses? |
| **Agent/orchestration** | Which model, tools, and knowledge sources are needed? Where does execution run? What happens on tool/model failures? |
| **Model deployment** | Is the model available in the required region and deployment type? Does capacity meet expected concurrency and throughput? |
| **Data and search** | Where is source data stored? How is it ingested, indexed, refreshed, and permission-filtered? What are the search capacity and availability needs? |
| **Identity and permissions** | Which identity does each component use? Grant only the roles needed on each resource. Prefer managed identity over application secrets when supported. |
| **Network** | Are public endpoints acceptable, or are private endpoints and VNet integration required? Verify DNS, routes, firewall rules, and service-to-service access. |
| **Monitoring** | Collect model latency, token usage, request/error rates, agent activity, search health, and diagnostic logs at the scopes needed to troubleshoot. |
| **Dependencies and recovery** | Which service failure blocks the request path? Plan retries, timeouts, fallback behavior, backups, and recovery targets where required. |

## Check regions and boundaries early

Confirm every required model, agent feature, and dependent Azure service is available in the target region. Match deployment choice to data-processing and residency requirements. Use Foundry resources and projects to organize governance and development access; connect storage, search, and other services with the right identities and network rules.

Private networking does not automatically grant data access. For example, a project managed identity may also need data-plane roles on Azure Storage, Azure AI Search, or Cosmos DB, and private endpoint/DNS configuration for those services.

## Plan for load by component

Estimate requests per second, concurrency, prompt and output sizes, and peak periods. Check model throughput and quota separately from application compute and search capacity. These layers may have different scaling controls and bottlenecks. Monitor them independently so you can identify which component needs more capacity.

## Example: handbook assistant

The web app sends a question to an agent. The agent calls a model and retrieves handbook passages from a search service. The infrastructure plan identifies the target region, data boundary, model deployment and throughput, search index and refresh process, agent identity permissions, network path to Search, and monitoring for latency and errors across both model and retrieval calls.

## Pre-production checklist

- Required services and model deployments exist in the chosen region.
- Data storage, processing location, and access boundaries satisfy requirements.
- Each app/service identity has least-privilege access to its dependencies.
- Private connectivity, endpoint routing, DNS, and firewall rules work when required.
- Peak traffic fits app compute, model throughput/quota, and search capacity.
- Monitoring and diagnostics cover the request path and its dependencies.
- Critical dependencies have defined timeout, retry, fallback, and recovery behavior.

Further reading: [Microsoft Foundry architecture](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/architecture) and [Architecture pattern for AI workloads on Azure](https://learn.microsoft.com/en-us/azure/well-architected/ai/architecture-pattern).
