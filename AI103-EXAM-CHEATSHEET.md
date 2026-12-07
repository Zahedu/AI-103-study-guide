# AI-103 exam cheatsheet

Fast, one-line reminders for concepts covered in study sessions. Add new concepts at the end of each session; keep entries concise and avoid duplicating the detailed explanations in topic references.

## Topic 1 — Choose a model for a task

- **LLM vs. SLM:** These describe model scale; size alone does not tell you which task or input types the model supports.
- **Text vs. multimodal:** Check the model’s documented input and output types; multimodal does not mean it supports every modality.
- **General-purpose language model:** Handles a range of language tasks, but may not be the best fit for every specialized job.
- **Code model:** Optimized for code-related tasks such as generating, completing, or explaining code.
- **Task-specific model:** Built for a narrower operation, such as embeddings, speech recognition, translation, or image generation.
- **Foundry Tools:** Azure AI service capabilities for specific tasks; choose them when their operation matches the requirement.
- **Overlapping labels:** Scale, modality, and task are separate dimensions, so one model may be small, multimodal, and task-focused at the same time.
- **Input/output fit:** First confirm the candidate accepts the required data and produces the required result or format.
- **Quality:** Test representative examples against the task’s required accuracy; public benchmarks are only a starting point.
- **Latency:** Measure response time with realistic inputs, outputs, and traffic.
- **Cost:** Estimate expected usage with current pricing and the workload’s typical request sizes and volume.
- **Deployment fit:** Confirm model, region, data-processing, capacity, and deployment-option requirements.
- **Exam selection rule:** Eliminate options that fail a hard input/output or deployment constraint, then compare quality, latency, and cost.

See the fuller explanation in [Model categories: quick reference](MODEL-CATEGORIES-QUICK-REFERENCE.md).

## Topic 2 — Choose Foundry services

- **Foundry Models:** Run inference; chat models generate responses, while embedding models create vectors.
- **Azure AI Search:** Indexes content and retrieves relevant results; vector search is one supported retrieval method.
- **Grounding:** Supplies relevant evidence, often retrieved passages, to help a model answer from trusted content.
- **Grounding flow:** Retrieve relevant evidence, then pass it to the generative model as context for its answer.
- **Indexing:** Azure AI Search stores prepared content and metadata in a searchable index; the index is not the original source files.
- **Vector search:** An embedding model creates vectors; Azure AI Search indexes and retrieves them for similarity search.
- **Foundry Tools:** Provide specialized processing such as speech recognition, translation, and structured content extraction.
- **Content Understanding:** Analyzes documents and other media to extract structured text, fields, or metadata.
- **Multimodal processing:** Use a multimodal model to understand supported media and respond; use Content Understanding when you need structured extraction.
- **Foundry Agent Service:** Coordinates a model with tools when a task involves decisions or multiple steps.
- **Microsoft Agent Framework:** Build code-first workflows that combine fixed processing steps with agents where language reasoning is useful; Foundry’s visual workflow designer retired December 1, 2026.
- **Orchestration patterns:** Choose sequential for ordered stages, concurrent for independent tasks, handoff for specialist routing, group chat for collaboration, or Magentic for manager-led dynamic coordination.
- **Exam component map:** Process prepares content, Search indexes and retrieves it, a model generates, and an agent orchestrates.

## Topic 3 — Choose retrieval and indexing methods

- **Chunking:** Breaks long content into useful passages so retrieval can return focused evidence.
- **Embeddings:** Represent content and queries as vectors so vector search can find semantic similarity.
- **Index:** Stores searchable text, vectors, and metadata for retrieval.
- **Keyword search:** Finds text matches and is useful for exact terms, names, and codes.
- **Vector search:** Finds semantically similar content even when wording differs.
- **Hybrid search:** Combines keyword and vector results to capture exact wording and semantic matches.
- **Semantic ranker:** Reranks an initial result set for semantic relevance; it does not retrieve new candidates.
- **Precision@k:** Measures how many of the top k results are relevant.
- **Recall@k:** Measures how many known relevant results appear in the top k.
- **Retrieval evaluation:** Compare realistic queries against known relevant passages and assess both relevance and coverage.

## Topic 4 — Choose agent memory, tools, and knowledge integrations

- **Conversation state:** Carries recent messages and working context within a conversation.
- **Durable memory:** Preserves relevant user or agent information across conversations, partitioned by a stable scope.
- **Memory store:** Holds durable memory records; configure the chat and embedding model deployments that process and search those records.
- **Embedding model:** Represents memory text and queries as vectors to retrieve semantically related memories; it does not generate conversational replies.
- **Memory search tool:** Foundry's `memory_search_preview` tool connects an agent to a configured memory store and scope so it can retrieve and update memories.
- **Memory update delay:** Automatic memory writes may be debounced until the conversation has been inactive for the configured interval.
- **Knowledge source:** Supplies evidence from documents or data, such as a handbook searched with file search or an index.
- **Knowledge-source use case:** Upload a company handbook to file search or index it for retrieval; the agent searches relevant passages to ground policy answers, while Foundry handles document parsing and indexing after setup.
- **File-search setup:** Upload the handbook, add it to a vector store, attach File Search to the agent in the Foundry portal or its code definition, then test with a question answerable only from the handbook.
- **Action tool:** Calls an API or system to get live data or perform an operation, such as checking an order.
- **Integration choice:** Use context for this conversation, memory for durable personalization, knowledge retrieval for authoritative content, and action tools for live queries or operations.

See the fuller explanation in [Agent memory, tools, and knowledge](AGENT-MEMORY-TOOLS-QUICK-REFERENCE.md).
See the setup steps and Python code in [Foundry memory store setup](AGENT-MEMORY-STORE-SETUP.md).

## Topic 5 — Design infrastructure for AI apps and agents

- **Architecture layers:** Connect the user app, agent/orchestration, model inference, and data/search components with clear responsibilities.
- **Identity and access:** Give each component least-privilege permissions to the resources it needs; managed identities help avoid embedded secrets.
- **Network design:** Choose public or private connectivity based on isolation requirements and plan endpoints, routes, and access between dependent services.
- **Region and boundaries:** Verify required model/service availability, data-processing location, residency requirements, and project/resource access boundaries.
- **Monitoring:** Track latency, token use, request volume, errors, agent activity, and search health across the system.
- **Scaling and dependencies:** Plan app capacity, model throughput/quota, and search capacity independently; identify failure-critical dependencies and recovery needs.
- **Infrastructure design check:** Validate region/data boundaries, private connectivity, identity permissions, monitoring, and peak-load capacity before production.

See the fuller explanation in [AI infrastructure design](AI-INFRASTRUCTURE-DESIGN-QUICK-REFERENCE.md).

## Topic 6 — Choose deployment options

- **Model deployment:** Hosts a selected model for inference; the app or agent calls it using the configured deployment and endpoint.
- **Agent deployment:** Puts agent instructions, tools, and orchestration into service; an app invokes the configured agent when it needs those capabilities.
- **Standard deployment:** Pay-as-you-go model capacity; can suit variable or bursty traffic, with best-effort throughput characteristics.
- **Provisioned deployment:** Reserves model processing capacity for steadier, predictable throughput; check model-specific PTU needs and availability.
- **Processing boundary:** Global can process across Azure regions, Data Zone stays within a defined zone such as EU, and regional/geography deployments keep processing within the selected Azure geography where supported.
- **Deployment selection:** Match model availability, region/data boundary, traffic and latency needs, capacity/quota, authentication, and app endpoint configuration.
- **EU steady-throughput example:** Consider Data Zone Provisioned when supported and available; the app invokes the agent if it needs the agent's configured tools.

See the fuller explanation in [AI model and agent deployments](AI-MODEL-AGENT-DEPLOYMENTS-QUICK-REFERENCE.md).

## Topic 7 — Integrate Foundry projects with CI/CD

- **CI/CD pipeline:** Automates source-based checks, deployment, environment configuration, and validation.
- **OIDC federation:** Lets a CI/CD workflow authenticate to Azure with a short-lived identity token instead of a stored long-lived client secret.
- **Environment settings:** Keep project endpoints, regions, and model deployment names configurable for each target environment.
- **Provision vs. deploy:** Provisioning creates or updates infrastructure; deployment publishes application or agent changes.
- **Smoke test:** Invoke the deployed app or agent and check its response so a successful deployment step is not mistaken for a healthy service.
- **Release validation:** Make the pipeline fail when its post-deployment request returns an empty or unusable result.

See the fuller explanation in [Foundry CI/CD](CI-CD-FOUNDRY-QUICK-REFERENCE.md).

## Topic 8 — Manage capacity and cost

- **Quota:** Capacity available to allocate to model deployments; insufficient remaining quota can prevent creating or expanding a deployment.
- **Rate limit:** Limits request/token flow for a deployment; a burst beyond RPM or TPM can trigger throttling.
- **HTTP 429:** Usually signals rate limiting; inspect request/token rates, concurrency, retries, and rate-limit headers.
- **Throughput:** Actual work processed over time; configured TPM or allocated capacity does not guarantee achieved throughput.
- **Pay-as-you-go cost:** Estimate using expected input/output token usage and the current model/deployment pricing.
- **Provisioned capacity:** Allocate model processing capacity for predictable throughput needs; validate workload sizing and regional capacity.
- **Cost monitoring:** Use usage metrics to understand request/token patterns and cost management/budgets to track spend.

See the fuller explanation in [Capacity and cost](CAPACITY-COST-QUICK-REFERENCE.md).

## Topic 9 — Monitor AI systems and data

- **Operational signals:** Track request/run success, errors, latency, and token usage across the application, agent, model, and tools.
- **Traces:** Correlated execution steps show model calls, tool arguments/results, timing, and errors to help locate a failure.
- **Indexer health:** Inspect run details and per-document warnings/errors; an overall successful run can still have document-level issues.
- **Retrieval relevance:** Test representative queries against expected relevant passages; healthy latency alone does not mean retrieval is useful.
- **Quality monitoring:** Evaluate representative answers for relevance, grounding, and safety, and compare with a baseline over time.
- **Accuracy troubleshooting:** Inspect traces and tool results, verify ingestion and indexing, then compare retrieved evidence with expected passages.
- **Trace privacy:** Telemetry may contain prompts, outputs, and tool data, so restrict access and configure retention appropriately.

See the fuller explanation in [AI monitoring](AI-MONITORING-QUICK-REFERENCE.md).

## Topic 10 — Secure AI systems

- **Managed identity:** Gives an Azure resource an identity it can use to request tokens without storing long-lived credentials in app code.
- **Keyless access:** When the target supports Microsoft Entra authentication, use a managed identity instead of retrieving a stored key.
- **RBAC assignment:** Connects an identity to a role at a scope; the identity says who, role says allowed actions, and scope says which resources.
- **Least privilege:** Grant only necessary operations at the narrowest practical resource scope.
- **Separated identities:** Give an assistant read access and a distinct indexing app write access so the assistant cannot modify source documents.
- **Secret handling:** If a key is unavoidable, store it in a secret manager and retrieve it securely at runtime, never from committed code/configuration.
- **Private networking:** Private endpoints and network restrictions reduce public exposure while preserving approved service connectivity.

See the fuller explanation in [Secure AI systems](AI-SECURITY-QUICK-REFERENCE.md).

## Topic 11 — Apply responsible AI controls

- **Content moderation:** Detect or filter harmful text or images using application-appropriate categories and thresholds.
- **Prompt Shields:** Detect direct prompt attacks and malicious instructions in documents; they do not prove content is harmful, true, grounded, or compliant.
- **Document attacks:** Enable document attack scanning where needed and configure the application to block or annotate detections; treat embedded instructions as untrusted data.
- **Evaluations:** Measure model/application behavior against safety, relevance, grounding, and task criteria on representative cases; evaluations do not guarantee each live answer.
- **Evidence and traces:** Preserve protected source references and execution traces to review how answers were produced.
- **Human approval:** Gate consequential actions with authorized human review, even when the model recommends the action.
- **Tool constraints:** Limit tools and operations, validate inputs/outputs, and enforce authorization outside model instructions.
- **Grounding detection:** Azure AI Content Safety groundedness detection is scheduled to retire April 30, 2027; check current Foundry evaluation or customer-owned validation options.

See the fuller explanation in [Responsible AI controls](RESPONSIBLE-AI-CONTROLS-QUICK-REFERENCE.md).
