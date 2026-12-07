# Agent memory, tools, and knowledge: quick reference

An agent combines a model with conversation context, optional durable memory, knowledge sources, and callable tools. Decide what information it needs, when it needs it, and whether it must answer a question or perform an action.

## Separate the information and capabilities

| Component | Purpose | Example |
| --- | --- | --- |
| **Conversation state** | Carries messages and context through the current conversation. It may include recent turns or a summary. | Keep track of which product the user is troubleshooting in this chat. |
| **Durable memory** | Preserves useful information across conversations, usually scoped to a user or group. | Remember a user's preferred language. |
| **Knowledge source** | Supplies evidence for answers from maintained or uploaded content. | Retrieve warranty terms from a handbook or indexed product documents. |
| **Action tool** | Queries a live system or performs an operation. | Call an order API to retrieve the current shipment status. |

Put information in conversation context when it is only needed for the current exchange. Use durable memory for relevant, reusable details. Use a knowledge source for authoritative facts that come from documents or data. Use an action tool when the agent needs current system data or must cause an operation.

## Foundry memory store and model deployments

Foundry Memory is a managed long-term memory feature. A memory store holds durable memory records and defines memory behavior. Creating the store requires existing model deployments:

- **Chat model deployment:** processes conversation content to help extract or update memories.
- **Embedding model deployment:** converts memory text and search queries into vectors so the store can retrieve semantically related memories.

These are configured for the store, not for each memory item. The agent's chat model can often be reused for the memory store's chat model role. The embedding model is a separate deployment with embedding capability.

## Memory search tool

The built-in Foundry tool type is currently named `memory_search_preview`. Attach it to the agent definition and configure the memory store name and scope. The tool lets the agent retrieve relevant memories during a turn and schedules updates from conversation content. Automatic writes are delayed until the configured inactivity period has elapsed. The current Microsoft memory feature and API are in preview, so check the documentation for current API details.

Scope partitions memory. For a multi-user application, use a stable per-user identity (the documented `{{$userId}}` pattern with the appropriate identity header or authentication context) so one user's memory is not shared with another. Use the same identity when storing and retrieving. Set retention and memory options to suit the application.

## Example: customer support agent

1. The memory store retains the customer's stable language preference, isolated by user scope.
2. The handbook is connected as a knowledge source, such as file search or a search index; retrieved passages ground policy answers.
3. An order-status API is exposed as an action tool; the agent calls it to fetch current shipment information.
4. The current conversation retains short-lived details, such as which order the customer is asking about.

The memory tool does not replace document search, and the knowledge source does not automatically perform live business actions. Configure each integration for its purpose and grant only the needed access.

## Quick decision cues

- **Need continuity across separate conversations?** Use durable memory.
- **Need an answer grounded in a handbook or document set?** Use a knowledge source and retrieve relevant evidence.
- **Need current information from a business system or need to change something?** Use an action tool.
- **Need a fact only for the current exchange?** Keep it in conversation state/context.

Further reading: [Create and use memory in Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/memory-usage) and [Foundry Agent Service overview](https://learn.microsoft.com/en-us/azure/foundry/agents/overview).

For a step-by-step Python example that creates a store and connects it to an agent, see [Foundry memory store setup](AGENT-MEMORY-STORE-SETUP.md).
