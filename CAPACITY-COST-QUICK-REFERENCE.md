# Capacity and cost: quick reference

## Capacity terms

- **Quota:** The amount of capacity Azure allows a subscription or project to allocate to deployments. For standard model deployments, quota is commonly allocated in tokens per minute (TPM). Quota can constrain creating or increasing deployments.
- **Rate limit:** The request and token rate a particular deployment can handle, often expressed with requests per minute (RPM) and TPM. A short traffic burst can exceed a limit even if the longer-period average is below it.
- **429 response:** Usually indicates a request was throttled by a rate limit. Check the deployment's RPM/TPM limits, actual request/token rate, concurrency, retry behavior, and response headers. If deployment creation or expansion is blocked, check available quota allocation.
- **Throughput:** The work actually processed over time. An assigned limit or allocated capacity is not a guarantee of application throughput; request sizes, concurrency, and response latency also matter.

Quota mechanics and RPM-to-TPM relationships vary by model and deployment type, so verify the current Foundry quota documentation for the selected model.

## Cost and capacity planning

- **Pay-as-you-go:** Estimate expected input and output token volume using the current price for the selected model and deployment type; actual cost varies with usage.
- **Provisioned throughput:** Allocates model processing capacity for workloads with predictable throughput needs. Size capacity against measured demand and confirm availability; quota approval alone does not guarantee capacity is available in a region.
- **Monitor usage and spend:** Inspect request and token metrics to understand workload patterns. Use cost management and budgets to track estimated and billed spend and alert on budget thresholds.
- **Reduce waste:** Right-size prompts and outputs, choose a model that meets quality needs at appropriate cost, and scale capacity to observed demand.

## Example

If an app receives `429` errors during brief bursts but daily spend remains within budget, investigate RPM/TPM rate limits, concurrency, and retry patterns first. If you cannot allocate more TPM to a new deployment, inspect the remaining quota and existing allocations.

## Exam cue

Separate the question: quota limits deployable allocation; rate limits throttle request flow; throughput is achieved work; cost is billed consumption or allocated capacity according to deployment type.

## Current documentation

- [Manage Foundry quotas](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota)
- [Understand performance and latency](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/latency)
- [View Foundry project costs](https://learn.microsoft.com/en-us/azure/foundry/how-to/view-project-costs)
