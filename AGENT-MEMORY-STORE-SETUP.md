# Foundry memory store setup: Python quick guide

This guide shows the core setup for a prompt agent that remembers user preferences across conversations. Foundry Memory and its Memory Store API are currently in preview, so check the linked Microsoft documentation for current SDK and API requirements before using this in an application.

## What you need first

1. An Azure subscription and a Microsoft Foundry project with permission to create and use agents and memory stores.
2. A deployed chat model in the project, for example `gpt-5.2`.
3. A deployed embedding model in the project, for example `text-embedding-3-small`.
4. Python with the current `azure-ai-projects` and `azure-identity` packages.

The chat deployment processes conversation content for memory. The embedding deployment makes memories and queries searchable by semantic similarity. You can usually use your agent's chat deployment for the memory store's chat model too.

## 1. Configure the project and model deployment names

Install the SDK packages:

```powershell
pip install "azure-ai-projects>=2.3.0" azure-identity
```

Set these environment variables in your shell. Get the project endpoint from the Foundry project overview and use the exact deployment names shown under model deployments:

```powershell
$env:FOUNDRY_PROJECT_ENDPOINT = "<your-project-endpoint>"
$env:MEMORY_STORE_CHAT_MODEL_DEPLOYMENT_NAME = "<chat-model-deployment-name>"
$env:MEMORY_STORE_EMBEDDING_MODEL_DEPLOYMENT_NAME = "<embedding-model-deployment-name>"
```

For local development, sign in with Azure CLI (`az login`) so `DefaultAzureCredential` can authenticate. In production, use a managed identity and grant it the required Foundry permissions. Keep credentials out of source code.

## 2. Create the memory store

The store keeps durable memory records. Configure the model deployments and the memory categories you want enabled when you create it.

```python
import os

from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import (
    MemoryStoreDefaultDefinition,
    MemoryStoreDefaultOptions,
)
from azure.identity import DefaultAzureCredential

project_client = AIProjectClient(
    endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential(),
)

memory_store_name = "customer-memory"
chat_model = os.environ["MEMORY_STORE_CHAT_MODEL_DEPLOYMENT_NAME"]
embedding_model = os.environ["MEMORY_STORE_EMBEDDING_MODEL_DEPLOYMENT_NAME"]

definition = MemoryStoreDefaultDefinition(
    chat_model=chat_model,
    embedding_model=embedding_model,
    options=MemoryStoreDefaultOptions(
        chat_summary_enabled=True,
        user_profile_enabled=True,
        # Set procedural_memory_enabled or default_ttl_seconds here if needed.
    ),
)

memory_store = project_client.beta.memory_stores.create(
    name=memory_store_name,
    definition=definition,
    description="Durable customer preferences and conversation summaries",
)

print(f"Created memory store: {memory_store.name}")
```

Create the store once and keep its name in your app configuration. If it already exists, use the existing store rather than trying to create it again. Choose retention settings to match your data lifecycle; the current preview exposes a store-level default TTL.

## 3. Attach the memory search tool to a prompt agent

The tool is the agent's connection to the store. A per-user scope keeps each user's memories separate. `{{$userId}}` is resolved from the identity on the response request; when your backend calls on behalf of users, pass a stable ID with the documented `x-memory-user-id` header.

```python
from azure.ai.projects.models import MemorySearchPreviewTool, PromptAgentDefinition

memory_tool = MemorySearchPreviewTool(
    memory_store_name=memory_store_name,
    scope="{{$userId}}",
    # Default update delay is 300 seconds (5 minutes).
)

agent = project_client.agents.create_version(
    agent_name="CustomerSupport",
    definition=PromptAgentDefinition(
        model=chat_model,
        instructions=(
            "Help the user. Use relevant saved preferences for personalization. "
            "Do not treat memory as authoritative product or policy documentation."
        ),
        tools=[memory_tool],
    ),
)

print(f"Created agent: {agent.name}, version {agent.version}")
```

The memory tool does not automatically connect the agent to a handbook or other reference corpus. Add a separate knowledge tool, such as file search or a search index, for that information.

## 4. Check that recall works

Create one conversation, share a stable preference, wait for the update delay, then start a **new** conversation for the same user and ask about it. With a backend acting on behalf of an end user, pass the same stable user ID on both calls.

The core Responses API call pattern is:

```python
openai_client = project_client.get_openai_client()
conversation = openai_client.conversations.create()

response = openai_client.responses.create(
    input="I prefer replies in Italian.",
    conversation=conversation.id,
    extra_body={
        "agent_reference": {"name": agent.name, "type": "agent_reference"}
    },
    extra_headers={"x-memory-user-id": "<stable-user-id>"},
)
```

For recall, create another conversation and send a question such as “What language should you use for replies?” with the same agent reference and same `x-memory-user-id`. Automatic updates are delayed, so an immediate second request might run before the preference has been stored. For an interactive demo, configure a shorter `update_delay`; use an appropriate delay for the actual application.

## Troubleshooting cues

- **Authentication error:** Confirm the signed-in identity or project managed identity has the required Foundry permissions.
- **No memory is recalled:** Confirm the store name, memory tool attachment, update delay, and user scope/identity all match.
- **A different user sees the memory:** Check that the scope resolves to each end user's stable identity and is not shared across users.
- **The agent cites the wrong source:** Memory is for continuity and personalization; use a knowledge source for authoritative handbook or product facts.

Microsoft references: [Create and use memory in Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/memory-usage) · [Quickstart: Give a hosted agent persistent memory](https://learn.microsoft.com/en-us/azure/foundry/agents/quickstarts/quickstart-memory-hosted-agent).
