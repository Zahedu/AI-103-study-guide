# Model and agent deployments: quick reference

A **model deployment** makes a selected model available for inference. An **agent deployment or configured agent** puts the model together with instructions, tools, orchestration, and the invocation path an application uses. They are related, but they are not the same deployment decision.

## Model deployment choices

Choose a model deployment based on the workload and constraints:

| Requirement | Deployment direction |
| --- | --- |
| Variable or bursty requests; pay for usage | **Standard** (pay-as-you-go), when the model and region support it |
| Steady, predictable high throughput or lower latency variation | **Provisioned** capacity, after estimating demand and checking capacity/quotas |
| Large work that can run asynchronously | **Batch**, where supported |
| Prompts and responses can be processed globally | **Global** processing options |
| Keep model processing inside a defined data zone, such as EU | **Data Zone** options |
| Keep processing within a selected Azure geography | **Regional/geography** options, where available |

These are not all mutually exclusive labels: a deployment type combines processing boundary and capacity/billing characteristics. For example, **Data Zone Provisioned** combines EU-zone processing with reserved throughput. Verify the selected model supports that type in the required region, and confirm quota/capacity before planning around it. Deployment names and availability can change; consult current Foundry model deployment documentation.

## Agent setup and application connection

- A **prompt agent** is a managed agent definition/version with instructions, a model, and configured tools. The application invokes that agent through the supported Foundry endpoint/API and references the agent, instead of calling only the model directly.
- A **hosted agent** runs the agent's code in Foundry. Deploying it creates a dedicated endpoint and Microsoft Entra agent identity; grant that identity access to external Azure resources the agent uses.
- A **direct model application** can call the model deployment endpoint and deployment name without an agent when it does not need agent orchestration or tools.

For every environment, configure the correct project or hosted-agent endpoint, model deployment name or agent reference, authentication method, network path, and permissions. Keep dev/test/prod values separate and don't hard-code credentials.

## Example: EU support agent with steady traffic

The system must keep model processing within the EU data zone, handle steady predictable volume, and let the agent call an order tool. First verify the chosen model offers **Data Zone Provisioned** deployment in the required setup and that capacity is available. Configure the agent with that model and the order tool, grant the agent identity only the required order API/resource access, and have the app invoke the agent endpoint/reference. The agent—not a direct model-only call—coordinates the model and its tool.

## Quick selection questions

1. Is the application calling a model directly or invoking an agent with tools?
2. Which models, deployment types, and regions are available for the requirement?
3. Is traffic bursty, steady, or asynchronous, and what throughput/latency is required?
4. Where may prompts and responses be processed?
5. How will the application authenticate and reach the endpoint in each environment?

Further reading: [Model deployment types](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types), [Deploy a hosted agent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/deploy-hosted-agent), and [Hosted agents](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents).
